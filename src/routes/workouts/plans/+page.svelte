<script lang="ts">
	import PageHeader from '$lib/components/PageHeader.svelte';
	import Card from '$lib/components/Card.svelte';
	import Button from '$lib/components/Button.svelte';
	import Icon from '$lib/components/Icon.svelte';
	import EmptyState from '$lib/components/EmptyState.svelte';
	import type { PageData } from './$types';

	let { data }: { data: PageData } = $props();
</script>

<svelte:head><title>Plans · Fitness Tracker</title></svelte:head>

{#snippet headerActions()}
	<Button href="/workouts/plans/new" variant="primary" size="md">
		<Icon name="plus" size={18} />
		New
	</Button>
{/snippet}

<PageHeader title="Plans" back="/workouts" actions={headerActions} />

<div class="page grid grid-cols-1 gap-3 split:grid-cols-2">
	{#if data.plans.length === 0}
		<div class="split:col-span-2">
			<EmptyState
				icon="dumbbell"
				title="No plans yet"
				description="Group exercises into a routine, then start it with one tap on workout day."
			>
				<Button href="/workouts/plans/new" variant="primary">Create a plan</Button>
			</EmptyState>
		</div>
	{:else}
		{#each data.plans as plan (plan.id)}
			<Card href={`/workouts/plans/${plan.id}`}>
				<div class="flex items-center justify-between">
					<p class="font-medium text-[var(--color-text)]">{plan.name}</p>
					<Icon name="chevron-right" size={18} class="text-[var(--color-text-muted)]" />
				</div>
				<p class="text-sm text-[var(--color-text-muted)] mt-1">
					{plan.exerciseCount} {plan.exerciseCount === 1 ? 'exercise' : 'exercises'}
				</p>
			</Card>
		{/each}
	{/if}
</div>
