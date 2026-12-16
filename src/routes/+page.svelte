<script lang="ts">
	type Todo = {
		id: string
		text: string
		done: boolean
	}
	type Filters = 'all' | 'active' | 'completed'

	let todos = $state<Todo[]>([])
	let filter = $state<Filters>('all')
	let filteredTodos = $derived(filterTodos())

	$effect(() => {
		const saved = localStorage.getItem('todos')
		if (saved) {
		todos = JSON.parse(saved).map((t: Todo) => ({ ...t, id: t.id ?? crypto.randomUUID() }))
		}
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

		todos = [...todos, { id: crypto.randomUUID(), text, done: false }]

		todoEl.value = ''
	}
// edit a todo when the user types in the input
	function editTodo(event: Event) {
		const inputEl = event.target as HTMLInputElement
		const index = +inputEl.dataset.index!
		todos[index].text = inputEl.value
	}
// togle a todo when the user clicks the checkbox and celebrate when all todos are completed
function toggleTodo(id: string) {
	const todo = todos.find((t) => t.id === id)
	if (!todo) return
	todo.done = !todo.done

	// every todo is ticked, so celebrate
	if (todos.every((t) => t.done)) celebrate()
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

//confetti celebration when all todos are completed
let confetti = $state<
	{ id: number; left: number; color: string; delay: number; size: number; drift: number }[]
>([])

function celebrate() {
	const colors = ['#6366f1', '#ec4899', '#f59e0b', '#10b981', '#3b82f6', '#ef4444']
	confetti = Array.from({ length: 50 }, (_, i) => ({
		id: i,
		left: Math.random() * 100,
		color: colors[Math.floor(Math.random() * colors.length)],
		delay: Math.random() * 0.4,
		size: 6 + Math.random() * 8,
		drift: Math.random() * 200 - 100
	}))
	setTimeout(() => (confetti = []), 3500)
}

</script>

<h1> To Do App</h1>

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
	{#each filteredTodos as todo (todo.id)}
		<label class:completed={todo.done} class="todo">
				<span class="text">{todo.text}</span>
				<input onchange={() => toggleTodo(todo.id)} checked={todo.done} type="checkbox" />
			</label>
		{:else}
			<p class="empty">Nothing here yet. Add a task above.</p>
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

<div class="confetti" aria-hidden="true">
	{#each confetti as c (c.id)}
		<span
			style="left: {c.left}%; background: {c.color}; width: {c.size}px; height: {c.size * 0.45}px; animation-delay: {c.delay}s; --drift: {c.drift}px"
		></span>
	{/each}
</div>

<style>
h1 {
	text-align: center;
	margin: 0 0 1.5rem;
	font-size: 2rem;
}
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
	display: flex;
	flex-direction: column;
	gap: 0.6rem;
	margin-block: 1rem;
}
.todo {
	display: flex;
	align-items: center;
	justify-content: space-between;
	gap: 1rem;
	padding: 1rem;
	cursor: pointer;
	background: var(--surface, #fff);
	border: 1px solid var(--border, #e3e5ee);
	border-radius: 12px;
	box-shadow: 0 1px 2px rgb(0 0 0 / 0.04);
	transition:
		opacity 0.3s,
		box-shadow 0.2s;
}
.todo:hover {
	box-shadow: 0 4px 12px rgb(0 0 0 / 0.08);
}
.text {
	flex: 1;
	min-width: 0;
	overflow-wrap: anywhere;
}
.todo input[type='checkbox'] {
	position: static;
	translate: none;
	flex-shrink: 0;
	width: 1.3rem;
	height: 1.3rem;
	accent-color: var(--accent, #6366f1);
	cursor: pointer;
}

/* completed todos fade and get a strikethrough */
.completed {
	opacity: 0.5;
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

.confetti {
	position: fixed;
	inset: 0;
	overflow: hidden;
	pointer-events: none;
	z-index: 100;
}
.confetti span {
	position: absolute;
	top: -20px;
	border-radius: 2px;
	animation: fall 2.4s ease-in forwards;
}
@keyframes fall {
	to {
		transform: translate(var(--drift), 105vh) rotate(720deg);
		opacity: 0;
	}
}
@media (prefers-reduced-motion: reduce) {
	.confetti {
		display: none;
	}
}

</style>
