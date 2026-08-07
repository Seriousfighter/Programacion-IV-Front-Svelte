<script lang="ts">
	import { onMount } from 'svelte';

	type User = {
		id: number;
		name: string;
		email: string;
		age: number;
	};

	type UserForm = {
		name: string;
		email: string;
		age: string;
	};

	const API_BASE = 'http://localhost:3000';

	let users = $state<User[]>([]);
	let loading = $state(true);
	let submitting = $state(false);
	let error = $state('');
	let editingId = $state<number | null>(null);
	let form = $state<UserForm>({
		name: '',
		email: '',
		age: '18'
	});

	async function request<T>(path: string, options?: RequestInit): Promise<T> {
		const response = await fetch(`${API_BASE}${path}`, {
			headers: {
				'Content-Type': 'application/json'
			},
			...options
		});

		if (!response.ok) {
			let message = 'Request failed';
			try {
				const body = await response.json();
				message = body?.message?.toString() ?? message;
			} catch {
				message = response.statusText || message;
			}
			throw new Error(message);
		}

		if (response.status === 204) {
			return undefined as T;
		}

		return (await response.json()) as T;
	}

	async function fetchUsers() {
		loading = true;
		error = '';
		try {
			users = await request<User[]>('/users');
		} catch (err) {
			error = err instanceof Error ? err.message : 'Could not load users';
		} finally {
			loading = false;
		}
	}

	onMount(fetchUsers);

	function resetForm() {
		form = {
			name: '',
			email: '',
			age: '18'
		};
		editingId = null;
	}

	function startEdit(user: User) {
		editingId = user.id;
		form = {
			name: user.name,
			email: user.email,
			age: String(user.age)
		};
	}

	async function submitForm(event: SubmitEvent) {
		event.preventDefault();
		submitting = true;
		error = '';

		const payload = {
			name: form.name.trim(),
			email: form.email.trim(),
			age: Number(form.age)
		};

		try {
			if (editingId === null) {
				await request<User>('/users', {
					method: 'POST',
					body: JSON.stringify(payload)
				});
			} else {
				await request<User>(`/users/${editingId}`, {
					method: 'PATCH',
					body: JSON.stringify(payload)
				});
			}

			resetForm();
			await fetchUsers();
		} catch (err) {
			error = err instanceof Error ? err.message : 'Could not save user';
		} finally {
			submitting = false;
		}
	}

	async function removeUser(id: number) {
		error = '';
		try {
			await request<{ message: string }>(`/users/${id}`, { method: 'DELETE' });
			users = users.filter((user) => user.id !== id);
			if (editingId === id) {
				resetForm();
			}
		} catch (err) {
			error = err instanceof Error ? err.message : 'Could not delete user';
		}
	}
</script>

<section class="users-page">
	<header>
		<h1>Users CRUD</h1>
		<p>Create, edit and delete users from your Nest API.</p>
	</header>

	{#if error}
		<p class="error">{error}</p>
	{/if}

	<form class="user-form" onsubmit={submitForm}>
		<label>
			Name
			<input
				type="text"
				bind:value={form.name}
				required
				placeholder="Jane Doe"
			/>
		</label>

		<label>
			Email
			<input
				type="email"
				bind:value={form.email}
				required
				placeholder="jane@example.com"
			/>
		</label>

		<label>
			Age
			<input type="number" min="18" bind:value={form.age} required />
		</label>

		<div class="actions">
			<button type="submit" disabled={submitting}>
				{submitting ? 'Saving...' : editingId === null ? 'Create user' : 'Update user'}
			</button>

			{#if editingId !== null}
				<button type="button" class="ghost" onclick={resetForm} disabled={submitting}>
					Cancel
				</button>
			{/if}
		</div>
	</form>

	{#if loading}
		<p>Loading users...</p>
	{:else if users.length === 0}
		<p>No users found.</p>
	{:else}
		<ul class="user-list">
			{#each users as user}
				<li>
					<div>
						<strong>{user.name}</strong>
						<p>{user.email} - {user.age} years</p>
					</div>
					<div class="row-actions">
						<button type="button" onclick={() => startEdit(user)}>Edit</button>
						<button type="button" class="danger" onclick={() => removeUser(user.id)}>
							Delete
						</button>
					</div>
				</li>
			{/each}
		</ul>
	{/if}
</section>

<style>
	.users-page {
		display: grid;
		gap: 1rem;
	}

	h1 {
		margin: 0;
	}

	p {
		margin: 0.3rem 0 0;
	}

	.user-form {
		display: grid;
		gap: 0.75rem;
		padding: 1rem;
		background: white;
		border: 1px solid #dbe3ef;
		border-radius: 0.75rem;
	}

	label {
		display: grid;
		gap: 0.35rem;
		font-weight: 600;
	}

	.actions,
	.row-actions {
		display: flex;
		gap: 0.5rem;
	}

	button {
		border: 0;
		padding: 0.45rem 0.75rem;
		border-radius: 0.5rem;
		background: #1d4ed8;
		color: white;
		font-weight: 600;
		cursor: pointer;
	}

	button:disabled {
		opacity: 0.6;
		cursor: not-allowed;
	}

	button.ghost {
		background: #475569;
	}

	button.danger {
		background: #b91c1c;
	}

	.user-list {
		list-style: none;
		padding: 0;
		margin: 0;
		display: grid;
		gap: 0.75rem;
	}

	.user-list li {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0.75rem 1rem;
		background: #ffffff;
		border: 1px solid #dbe3ef;
		border-radius: 0.75rem;
		gap: 0.75rem;
	}

	.error {
		padding: 0.65rem 0.75rem;
		border-radius: 0.5rem;
		background: #fee2e2;
		color: #991b1b;
		border: 1px solid #fecaca;
	}

	@media (max-width: 700px) {
		.user-list li {
			flex-direction: column;
			align-items: flex-start;
		}
	}
</style>
