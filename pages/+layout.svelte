<script>
	import '@evidence-dev/tailwind/fonts.css';
	import '../app.css';
	import { EvidenceDefaultLayout } from '@evidence-dev/core-components';
	export let data;
</script>

<EvidenceDefaultLayout
	{data}
	lightLogo="/logo.svg"
	darkLogo="/logo-dark.svg"
	homePageName="Overview"
	builtWithEvidence={false}
>
	<slot slot="content" />
</EvidenceDefaultLayout>

<style>
	/* Branded report header strip used at the top of each page */
	:global(.report-meta) {
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.5rem 1.5rem;
		margin: 0.25rem 0 1.75rem 0;
		padding-bottom: 0.75rem;
		border-bottom: 2px solid var(--grey-200, #e5e7eb);
	}
	:global(.report-meta__label) {
		font-size: 0.78rem;
		font-weight: 700;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--blue-700, #236aa4);
	}
	:global(.report-meta__period) {
		font-size: 0.82rem;
		color: var(--grey-500, #6b7280);
	}
	:global(.dark .report-meta) {
		border-bottom-color: rgba(255, 255, 255, 0.12);
	}
	:global(.dark .report-meta__label) {
		color: #71b9f4;
	}
	:global(.dark .report-meta__period) {
		color: #9ca3af;
	}

	/* Tighten section spacing for a cleaner, report-like rhythm */
	:global(.markdown h2) {
		margin-top: 2.25rem;
		padding-top: 0.5rem;
	}
</style>
