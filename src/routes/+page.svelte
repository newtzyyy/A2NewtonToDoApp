<script lang="ts">
	type Todo = {
		text: string
		done: boolean
	}
	type Filters = 'all' | 'active' | 'completed'

	let todos = $state<Todo[]>([])
	let filter = $state<Filters>('all')
	let filteredTodos = $derived(filterTodos())

	$effect(() => {
		const savedTodos = localStorage.getItem('todos')
		savedTodos && (todos = JSON.parse(savedTodos))
	})

	$effect(() => {
		localStorage.setItem('todos', JSON.stringify(todos))
	})
// add a new todo when the user presses enter in the input
	function addTodo(event: KeyboardEvent) {
		if (event.key !== 'Enter') return

		const todoEl = event.target as HTMLInputElement
		const text = todoEl.value
		const done = false

		todos = [...todos, { text, done }]

		todoEl.value = ''
	}
// edit a todo when the user types in the input
	function editTodo(event: Event) {
		const inputEl = event.target as HTMLInputElement
		const index = +inputEl.dataset.index!
		todos[index].text = inputEl.value
	}
// toggle a todo when the user clicks the checkbox
	function toggleTodo(event: Event) {
		const inputEl = event.target as HTMLInputElement
		const index = +inputEl.dataset.index!
		todos[index].done = !todos[index].done
	}
// set the filter when the user clicks a filter button
	function setFilter(newFilter: Filters) {
		filter = newFilter
	}
// filter the todos based on the current filter
	function filterTodos() {
		switch (filter) {
			case 'all':
				return todos
			case 'active':
				return todos.filter((todo) => !todo.done)
			case 'completed':
				return todos.filter((todo) => todo.done)
		}
	}
// how many todos are remaining
	function remaining() {
		return todos.filter((todo) => !todo.done).length
	}
// clear all completed todos
    function clearCompleted() {
	todos = todos.filter((item) => !item.done);
}

// how many todos are completed, as a percentage and as a count
let doneCount = $derived(todos.filter((item) => item.done).length);
let percent = $derived(todos.length ? Math.round((doneCount / todos.length) * 100) : 0)
</script>

<div class="progress" role="img" aria-label="{percent}% of todos completed">
	<svg viewBox="0 0 100 100">
		<circle class="track" cx="50" cy="50" r="42" pathLength="100" />
		<circle
			class="bar"
			cx="50" cy="50" r="42"
			pathLength="100"
			stroke-dasharray="100"
			stroke-dashoffset={100 - percent}
		/>
	</svg>
	<div class="label">
		<strong>{percent}%</strong>
		<small>{doneCount}/{todos.length} done</small>
	</div>
</div>

<input onkeydown={addTodo} placeholder="What needs to be done?" type="text" />

<div class="todos">
	{#each filteredTodos as todo, i}
		<div class:completed={todo.done} class="todo">
			<input oninput={editTodo} data-index={i} value={todo.text} type="text" />
			<input onchange={toggleTodo} data-index={i} checked={todo.done} type="checkbox" />
		</div>
	{/each}
</div>

<div class="filters">
	<button class:selected={filter === 'all'} onclick={() => setFilter('all')}>All</button>
	<button class:selected={filter === 'active'} onclick={() => setFilter('active')}>Active</button>
	<button class:selected={filter === 'completed'} onclick={() => setFilter('completed')}>Completed</button>
</div>

<p>{remaining()} remaining</p>
{#if doneCount > 0}
	<button type="button" class="clear" onclick={clearCompleted}>
		Clear {doneCount} completed
	</button>
{/if}
<style>
.progress {
	position: relative;
	width: 140px;
	height: 140px;
	margin: 0 auto 1.5rem;
}
.progress svg {
	width: 100%;
	height: 100%;
	rotate: -90deg;
}
.progress circle {
	fill: none;
	stroke-width: 9;
}
.track {
	stroke: var(--border, #e3e5ee);
}
.bar {
	stroke: var(--accent, #6366f1);
	stroke-linecap: round;
	transition: stroke-dashoffset 0.5s ease;
}
.label {
	position: absolute;
	inset: 0;
	display: grid;
	place-content: center;
	text-align: center;
}
.label strong {
	font-size: 1.75rem;
	line-height: 1;
}
.label small {
	color: var(--muted, #7a7f95);
	font-size: 0.75rem;
	margin-top: 0.25rem;
}
.todos {
	display: grid;
	gap: 0.6rem;
	margin-block: 1rem;
}

/* each todo becomes a card */
.todo {
	position: relative;
	background: var(--surface, #fff);
	border: 1px solid var(--border, #e3e5ee);
	border-radius: 12px;
	box-shadow: 0 1px 2px rgb(0 0 0 / 0.04);
	transition: opacity 0.3s, box-shadow 0.2s, transform 0.2s;
}
.todo:hover {
	box-shadow: 0 4px 12px rgb(0 0 0 / 0.08);
	transform: translateY(-1px);
}

/* completed todos fade and get a strikethrough */
.completed {
	opacity: 0.5;
}
.completed input[type='text'] {
	text-decoration: line-through;
}

/* text inputs */
input[type='text'] {
	width: 100%;
	box-sizing: border-box; /* stops the input overflowing its card */
	padding: 1rem;
	font: inherit;
	color: inherit;
	background: var(--surface, #fff);
	border: 1px solid var(--border, #e3e5ee);
	border-radius: 12px;
}
input[type='text']:focus {
	outline: 2px solid var(--accent, #6366f1);
	outline-offset: 2px;
}

/* the text inside a card has no box of its own */
.todo input[type='text'] {
	border: 0;
	background: transparent;
	padding-right: 3rem; /* room for the checkbox */
}
.todo input[type='text']:focus {
	outline-offset: -2px;
}

/* bigger, coloured checkbox */
input[type='checkbox'] {
	position: absolute;
	right: 1rem;
	top: 50%;
	translate: 0 -50%;
	width: 1.3rem;
	height: 1.3rem;
	accent-color: var(--accent, #6366f1);
	cursor: pointer;
}

/* filter buttons */
.filters {
	display: flex;
	justify-content: center;
	gap: 0.5rem;
	margin-block: 1rem;
}
.filters button {
	background: none;
	border: 1px solid var(--border, #e3e5ee);
	border-radius: 999px;
	padding: 0.35rem 1rem;
	color: inherit;
	font: inherit;
	cursor: pointer;
	transition: background 0.2s, color 0.2s, border-color 0.2s;
}
.filters button:hover {
	border-color: var(--accent, #6366f1);
}
.filters button.selected {
	background: var(--accent, #6366f1);
	border-color: var(--accent, #6366f1);
	color: #fff;
}

/* "x remaining" text */
p {
	text-align: center;
	color: var(--muted, #7a7f95);
	font-size: 0.9rem;
}

/* clear completed button */
.clear {
	display: block;
	margin: 0 auto;
	background: none;
	border: 0;
	color: var(--muted, #7a7f95);
	font: inherit;
	text-decoration: underline;
	cursor: pointer;
}
.clear:hover {
	color: #ef4444;
}
</style>
