<script lang="ts">
	export interface Props {
		id: string;
		title: string;
		logo: string;
	}

	let props: Props = $props();
</script>

<div
	class="px-4 py-4 flex flex-col items-center justify-start rounded-3xl bg-slate-900 border-2 border-white"
>
	<h1 class="font-header font-black text-4xl text-center">
		{props.title}
	</h1>
	<br />
	<div class="flex flex-row items-center justify-start w-full">
		<img src={props.logo} alt={props.title + " logo"} class="w-1/2" />
		<div class="flex flex-col items-end justify-center w-1/2">
			<a
				class="text-white text-center text-2xl"
				href={`https://robotleopard86.github.io/${props.id}`}
				>View Docs &#8594;</a
			>
			<br />
			<a
				class="text-white text-center text-2xl"
				href={`https://github.com/RobotLeopard86/${props.id}`}
				>View Repo &#8594;</a
			>
		</div>
	</div>
</div>
