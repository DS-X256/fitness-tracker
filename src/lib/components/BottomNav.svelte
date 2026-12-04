<script lang="ts">
	import { page } from '$app/state';
	import Icon from './Icon.svelte';

	const items = [
		{ href: '/', label: 'Home', icon: 'home' as const },
		{ href: '/meals', label: 'Meals', icon: 'meals' as const },
		{ href: '/shopping-list', label: 'Shopping', icon: 'cart' as const },
		{ href: '/workouts', label: 'Workouts', icon: 'dumbbell' as const },
		// Health groups the Body suite + Peptides behind one slot (see HealthNav for the sub-tabs).
		{ href: '/body', label: 'Health', icon: 'health' as const, match: ['/body', '/peptides'] },
		{ href: '/assistant', label: 'Coach', icon: 'sparkles' as const }
	];

	function isActive(item: { href: string; match?: string[] }) {
		if (item.href === '/') return page.url.pathname === '/';
		return (item.match ?? [item.href]).some((p) => page.url.pathname.startsWith(p));
	}
</script>

<!-- One nav, two shapes. Phone: a bar along the bottom edge. Wide (unfolded foldable, tablet,
     desktop): a full-height rail on the right edge. Both pad for the safe-area insets so nothing sits
     under the home indicator, rounded corners or a sensor cut-out. -->
<nav
	aria-label="Main"
	class="sticky bottom-0 z-30 flex bg-[var(--color-surface)]/95 backdrop-blur-sm border-t border-[var(--color-border)] pb-[env(safe-area-inset-bottom)] pl-[env(safe-area-inset-left)] pr-[env(safe-area-inset-right)]
		wide:order-last wide:top-0 wide:h-dvh wide:w-[calc(5.5rem+env(safe-area-inset-right))] wide:shrink-0 wide:flex-col wide:justify-center wide:gap-1.5 wide:border-t-0 wide:border-l wide:pl-0 wide:pt-[env(safe-area-inset-top)]"
>
	{#each items as item (item.href)}
		{@const active = isActive(item)}
		<a
			href={item.href}
			aria-current={active ? 'page' : undefined}
			class={`flex-1 flex flex-col items-center gap-0.5 py-2.5 text-xs font-medium transition-colors wide:flex-none wide:mx-2 wide:gap-1 wide:rounded-[var(--radius-md)] wide:py-2.5 ${
				active
					? 'text-[var(--color-accent)] wide:bg-[var(--color-accent)] wide:text-[var(--color-on-accent)]'
					: 'text-[var(--color-text-muted)] wide:hover:bg-[var(--color-surface-alt)]'
			}`}
		>
			<Icon name={item.icon} size={22} />
			{item.label}
		</a>
	{/each}
</nav>
