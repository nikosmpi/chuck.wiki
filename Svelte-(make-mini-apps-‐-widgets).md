This boilerplate theme can also implement various small Svelte widgets. To do this, simply place a div in the desired location and assign it a unique class for easy identification.

Next, create a new folder in the directory wp-content/themes/chuck/assets/source-js/scripts and name it after the widget (e.g., 'weather'). In this folder, create a file named index.js and input the following code:

```
import App from './App.svelte';

window.addEventListener('DOMContentLoaded', () => {
	const getSvelteAppElement = document.querySelector('.svelte-app');
	const app = new App({
		target: getSvelteAppElement,
                props: {
                    name: 'Hello world'
                }
	});
});
```
In the location where 'svelte-app' is referenced, substitute it with the unique class name of the div you've created. Additionally, you need to create another file named 'App.svelte'. This file will serve as the starting point for your application or widget. Below is an example demonstrating how SCSS can be utilized within the style section.

```
<script>
  let text1 = 'HELLO';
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
