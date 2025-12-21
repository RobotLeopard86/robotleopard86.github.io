<svelte:options runes={true} />

<script lang="ts">
	import Particles, { particlesInit } from "@tsparticles/svelte";
	import { loadSlim } from "@tsparticles/slim";

	import CacaoLogo from "./assets/cacao_logo.png";
	import ExathreadLogo from "./assets/exathread_logo.png";
	import JaguarLogo from "./assets/jaguar_logo.png";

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

<Particles id="tsparticles" class="" style="" options={particlesConfig} />

<main>
	<div
		class="w-screen min-h-screen flex items-center justify-center -z-50 dark"
		id="bg"
	>
		<div
			class="py-4 px-6 flex flex-col items-center justify-center w-1/3 z-40 rounded-3xl bg-slate-800"
		>
			<h1 class="font-header font-black text-4xl text-center">
				RobotLeopard86 Documentation Hub
			</h1>
			<br />
			<br />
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
				<ProjectCard id="Jaguar" title="Jaguar" logo={JaguarLogo} />
				<p class="text-white font-bold text-2xl">
					Silica documentation coming soon...
				</p>
			</div>
		</div>
	</div>
</main>
