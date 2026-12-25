<script lang="ts">
	import { twMerge } from 'tailwind-merge';
	import { ICON_SIZES, type IconProps } from './constants';
	let {
		size = 'md',
		role = 'img',
		ariaLabel = 'circle chevron down',
		class: klass,
		...rest
	}: IconProps = $props();
</script>

<svg
	xmlns="http://www.w3.org/2000/svg"
	fill="currentColor"
	{...rest}
	class={twMerge('shrink-0', ICON_SIZES[size], klass)}
	{role}
	aria-label={ariaLabel}
	viewBox="0 0 20 20"
>
	<path
		d="M7.53 8.22a.75.75 0 0 0-1.06 1.06l3 3a.75.75 0 0 0 1.06 0l3-3a.75.75 0 0 0-1.06-1.06l-2.47 2.47-2.47-2.47Z"
	/>
	<path
		fill-rule="evenodd"
		d="M17 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0Zm-1.5 0a5.5 5.5 0 1 1-11 0 5.5 5.5 0 0 1 11 0Z"
	/>
</svg>
