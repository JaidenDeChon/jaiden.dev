<script setup lang="ts">
/**
 * Static stand-in for the WebGL globe, shown wherever a WebGL context can't be created: headless renderers that
 * screenshot the page for thumbnails and link previews, and devices without WebGL. The art is a still of the globe in
 * the light theme, so it is used in both color modes.
 */
</script>

<template>
    <div
        class="hero-fallback 2xl:transform 2xl:translate-x-1/3 2xl:-mr-40 3xl:-mr-64 4xl:-mr-72 5xl:-mr-80 6xl:-mr-96"
        aria-hidden="true"
    >
        <img
            class="hero-fallback__globe"
            src="/img/earth/globe-light-static.webp"
            alt=""
            decoding="async"
            fetchpriority="high"
        >
    </div>
</template>

<style>
.hero-fallback {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100vw;
    height: 100dvh;
    overflow: hidden;
    /* Fade the globe out over roughly the bottom third so it melts into the page below. */
    mask-image: linear-gradient(to bottom, #000 0%, #000 62%, transparent 96%);
}

.hero-fallback__globe {
    /* The live globe scales with the viewport height and overflows narrow screens, so the still does the same. */
    flex-shrink: 0;
    width: 100dvh;
    max-width: none;
    height: auto;
    opacity: 0;
    animation: hero-fallback-fade-in 0.6s ease forwards;
}

@keyframes hero-fallback-fade-in {
    to {
        opacity: 1;
    }
}

@media (prefers-reduced-motion: reduce) {
    .hero-fallback__globe {
        animation: none;
        opacity: 1;
    }
}
</style>
