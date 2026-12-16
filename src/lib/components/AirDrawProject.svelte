<!-- eslint-disable svelte/no-navigation-without-resolve -->
<script lang="ts">
	import { base, resolve } from '$app/paths';

	const features = [
		'Pinch to draw, or toggle the marker in index-only mode.',
		'Choose four colors and adjust brush or eraser size.',
		'Draw on black, live camera, or foggy camera backgrounds.',
		'Save a PNG with the selected background and no interface overlays.'
	];
</script>

<main class="page airdraw">
	<a class="back-link" href={resolve('/projects')}>← Back to projects</a>
	<header class="detail-header">
		<div>
			<p class="eyebrow">Personal project / Computer vision</p>
			<h1>AirDraw</h1>
		</div>
		<div class="detail-header__summary">
			<p>
				Turn a hand movement into a brushstroke. A desktop webcam app for drawing in the air,
				experimenting, and saving what you create.
			</p>
			<dl class="detail-meta">
				<div>
					<dt>Status</dt>
					<dd>V1 complete</dd>
				</div>
				<div>
					<dt>Built</dt>
					<dd>September – December 2026</dd>
				</div>
			</dl>
		</div>
	</header>

	<figure class="demo">
		<video
			controls
			muted
			playsinline
			preload="none"
			poster={`${base}/images/project/airdraw/camera.png`}
			aria-label="AirDraw demo showing pinch drawing, camera backgrounds, index mode, and erasing"
		>
			<source src={`${base}/images/project/airdraw/demo.mp4`} type="video/mp4" />
			Your browser does not support this video. See the project on GitHub for the demo.
		</video>
		<figcaption>
			A 35-second demo of the actual application, at normal speed. Hand-controlled drawing with
			keyboard tool shortcuts.
		</figcaption>
	</figure>

	<div class="detail-body">
		<div class="detail-copy">
			<section>
				<h2>Why I built it</h2>
				<p>
					I wanted to explore computer vision through something I could actually use: drawing with
					my hand and saving the result. AirDraw grew from webcam and landmark experiments into a
					focused Python application.
				</p>
				<p>
					Pinching lowers the brush onto the canvas. For more comfortable positioning, index mode
					lets me move a single finger and tap Space to lift or lower the marker.
				</p>
			</section>
			<section>
				<h2>What it does</h2>
				<ul class="milestones">
					{#each features as feature (feature)}<li>{feature}</li>{/each}
				</ul>
			</section>
			<section>
				<h2>How it works</h2>
				<p>
					OpenCV captures and mirrors the webcam image. MediaPipe detects hand landmarks, and the
					app connects consecutive index-fingertip positions into continuous strokes. NumPy holds
					the drawing layer and combines it with the selected background.
				</p>
				<p>
					The controls and finger cursors sit on a temporary preview layer, so saved images contain
					the artwork and background without the interface.
				</p>
			</section>
			<section>
				<h2>Problems that taught me something</h2>
				<ul class="milestones">
					<li>
						Drawing dots each frame left gaps. Connecting positions made strokes continuous, while
						resetting the previous point prevented lines between separate gestures.
					</li>
					<li>
						A brush-color variable inside the frame loop kept resetting the selection. Debugging it
						made the difference between initialization and per-frame state clear.
					</li>
					<li>
						Losing hand tracking could leave an old drawing position behind. Explicit marker and
						stroke resets made resuming drawing predictable.
					</li>
					<li>
						Separating the camera, artwork, and interface made background switching, erasing, and
						clean PNG export work together.
					</li>
				</ul>
			</section>
			<section>
				<h2>A focused first version</h2>
				<p>
					The project includes eight camera-free regression tests around drawing boundaries,
					background composition, index controls, saving, and resource cleanup.
				</p>
				<p>
					Tracking can still wobble with lighting and hand movement. The current version uses a
					fixed pinch threshold and no position smoothing. It is a local desktop application, not a
					browser drawing tool.
				</p>
			</section>
		</div>
		<aside class="detail-aside">
			<p class="eyebrow">Working set</p>
			<h2>Technology</h2>
			<ul class="tag-list">
				<li>Python</li>
				<li>OpenCV</li>
				<li>MediaPipe</li>
				<li>NumPy</li>
			</ul>
			<a
				class="button button--solid"
				href="https://github.com/chrisvuletich/air-draw"
				target="_blank"
				rel="noreferrer">View on GitHub ↗</a
			>
		</aside>
	</div>
</main>

<style>
	.airdraw {
		padding-top: 2rem;
		padding-bottom: 3rem;
	}
	.demo {
		margin: 2.5rem 0 0;
	}
	.demo video {
		display: block;
		width: 100%;
		border: 1px solid var(--line-strong);
		background: #1e1e1e;
	}
	.demo figcaption {
		margin-top: 0.8rem;
		color: var(--ink-muted);
		font: 0.75rem/1.6 var(--mono);
	}
</style>
