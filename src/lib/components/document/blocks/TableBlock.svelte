<script lang="ts">
	import RichText from '../RichText.svelte';

	interface TableCell {
		plaintext: string;
		facets?: any[];
	}

	interface TableRow {
		cells: TableCell[];
	}

	interface Props {
		block: {
			rows: TableRow[];
			headerRow?: boolean;
			style?: 'default' | 'striped' | string;
			borders?: boolean;
			columnAlignments?: Array<'left' | 'center' | 'right' | string>;
		};
		hasTheme?: boolean;
	}

	const { block, hasTheme = false }: Props = $props();

	const rows = $derived(block.rows ?? []);
	const hasHeader = $derived(block.headerRow === true && rows.length > 0);
	const striped = $derived(block.style === 'striped');
	const bordered = $derived(block.borders === true);

	function alignClass(index: number): string {
		switch (block.columnAlignments?.[index]) {
			case 'center':
				return 'text-center';
			case 'right':
				return 'text-right';
			default:
				return 'text-left';
		}
	}
</script>

<div class="tableBlock my-2 w-full overflow-x-auto" class:themed={hasTheme}>
	<table
		class="min-w-full border-collapse text-sm"
		class:bordered
		class:striped
	>
		{#if hasHeader}
			<thead>
				<tr>
					{#each rows[0].cells as cell, c}
						<th scope="col" class="px-3 py-2 font-semibold {alignClass(c)}">
							<RichText plaintext={cell.plaintext} facets={cell.facets} {hasTheme} />
						</th>
					{/each}
				</tr>
			</thead>
		{/if}
		<tbody>
			{#each hasHeader ? rows.slice(1) : rows as row, r}
				<tr class:odd={striped && r % 2 === 1}>
					{#each row.cells as cell, c}
						<td class="px-3 py-2 align-top {alignClass(c)}">
							<RichText plaintext={cell.plaintext} facets={cell.facets} {hasTheme} />
						</td>
					{/each}
				</tr>
			{/each}
		</tbody>
	</table>
</div>

<style>
	.tableBlock table.bordered :global(th),
	.tableBlock table.bordered :global(td) {
		border: 1px solid currentColor;
		opacity: 0.9;
	}

	.tableBlock table.striped tbody tr.odd {
		background-color: rgba(127, 127, 127, 0.08);
	}
</style>
