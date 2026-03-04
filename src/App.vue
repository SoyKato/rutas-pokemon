<script setup>
import { RouterLink, RouterView } from 'vue-router';

</script>

<template>

<nav>

<RouterLink to="/">Home</RouterLink>
<RouterLink to="/about"> About</RouterLink>
<RouterLink to="/example"> Example</RouterLink>
<RouterLink to="/pokemon"> [ Pokemon ]</RouterLink>
</nav>

<RouterView/>
</template>



<style scoped></style>
