<script setup lang="ts">
const props = defineProps<{
	percent: number;
}>();

</script>

<template>
	<div class="h-4 bg-gray-500 shadow-2xl rounded-full overflow-hidden">
		<div class="h-full bg-gray-900" :style="{ width: props.percent.toFixed(2) + '%' }" role="progressbar"
			:aria-valuenow="props.percent.toFixed(2)" aria-valuemin="0" aria-valuemax="100"></div>
	</div>
</template>
