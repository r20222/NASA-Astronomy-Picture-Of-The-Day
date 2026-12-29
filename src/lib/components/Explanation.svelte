<script>
	let { explanation } = $props();

	// functie om target blank toe te voegen aan de linkjes in de explanation die dat nog niet hebben
	function addTargetBlank(html) {
		return html.replace(/<a\s/gi, '<a target="_blank" rel="noopener noreferrer" ');
	}
</script>

<section>
	<h2>Explanation:</h2>
	<p>{@html addTargetBlank(explanation)}</p>
</section>

<style>
	section {
		margin-bottom: 3rem;
		grid-area: explanation;
		color: var(--text);
	}
	section p {
		max-width: 40rem;
	}
</style>
