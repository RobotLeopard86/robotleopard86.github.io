<svelte:options runes={true} />

<script lang="ts">
	import Particles, { particlesInit } from "@tsparticles/svelte";
	import { loadSlim } from "@tsparticles/slim";

	import CacaoLogo from "./assets/cacao_logo.png";
	import ExathreadLogo from "./assets/exathread_logo.png";
	import JaguarLogo from "./assets/jaguar_logo.png";
	import AstraLogo from "./assets/astra_logo.png";

	import ProjectCard from "./lib/ProjectCard.svelte";

	let particlesConfig = {
		particles: {
			color: {
				value: "#ccaa00",
			},
			links: {
				enable: true,
				color: "#aa8800",
			},
			move: {
				enable: true,
			},
			number: {
				value: 200,
			},
		},
	};

	void particlesInit(async (engine) => {
		await loadSlim(engine);
	});
</script>

<Particles
	id="tsparticles"
	class="absolute w-dvh h-dvh"
	style=""
	options={particlesConfig}
/>

<main>
	<div
		class="w-screen min-h-screen flex items-center justify-center -z-50 dark"
	>
		<div
			class="py-4 px-6 flex flex-col items-center justify-center w-1/2 z-40 rounded-3xl bg-slate-800 gap-5"
		>
			<h1 class="font-header font-black text-4xl text-center">
				Owen Z. Siebers' Projects
			</h1>
			<div class="grid grid-cols-2 grid-rows-2 gap-5">
				<ProjectCard
					id="CacaoEngine"
					title="Cacao Engine"
					logo={CacaoLogo}
				/>
				<ProjectCard
					id="Exathread"
					title="Exathread"
					logo={ExathreadLogo}
				/>
				<ProjectCard 
					id="Jaguar"
					title="Jaguar"
					logo={JaguarLogo} 
				/>
				<ProjectCard 
					id="Astra"
					title="Astra"
					logo={AstraLogo} 
				/>
			</div>
		</div>
	</div>
</main>
