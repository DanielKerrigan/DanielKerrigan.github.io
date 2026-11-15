<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<h1>Daniel Kerrigan</h1>
<nav>
	<ul class="horizontal-list">
		<li><a href={resolve('/')}>About</a></li>
		<li><a href={resolve('/research')}>Research</a></li>
		<li><a href={resolve('/teaching')}>Teaching</a></li>
		<li><a href={resolve('/other')}>Other</a></li>
		<li>
			<a href="https://files.dankerrigan.me/daniel-kerrigan-resume.pdf">Resume</a>
		</li>
	</ul>
</nav>
