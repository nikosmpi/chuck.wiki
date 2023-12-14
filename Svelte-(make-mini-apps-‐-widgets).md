This boilerplate theme can also implement various small Svelte widgets. All you need to do is place a div at the location where you want it to be applied with a unique class so that it can be recognized.

Next, we create a new folder in the directory wp-content\themes\chuck\assets\source-js\scripts with the name of the widget (e.g., weather). In this folder, we create a file named index.js and write the following code:

```
import App from './App.svelte';

window.addEventListener('DOMContentLoaded', () => {
	const getSvelteAppElement = document.querySelector('.svelte-app');
	const app = new App({
		target: getSvelteAppElement,
	});
});
```
Where 'svelte-app' will be, place the unique class of the div you created. Also, you will create another file named App.svelte, inside which you will start the application - widget. Below, we see an example where in the style we can use SCSS.

```
<script>
	const text1 = 'HELLO';
	const text2 = 'WORLD';
</script>

<main>
	<span>
		{text1}
	</span>
	<div>
		{text2}
	</div>
</main>

<style lang="scss">
	main {
		span {
			color: red;
		}
		div {
			color: blue;
		}
	}
</style>
```
