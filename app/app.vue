<!-- <template>
  <div>
    Hello Nuxt 3

  </div>
</template> -->
<template>
  <div class="layout">
    <div class="sidebar">
      <h2 class="logo">My app</h2>
  <nav>
    <NuxtLink to="/">Home</NuxtLink> 
    <br><br>
    <NuxtLink to="/about">About</NuxtLink> 
    <br><br>
    <NuxtLink to="/contact">Contact</NuxtLink>
  </nav>
  </div>

<NuxtPage />

  
    
  

  </div>
</template>
<style scoped>
.layout {
  display: flex;
  height: 100vh;
}

.sidebar {
  width: 220px;
  background-color: #1e293b;
  color: #fff;
  padding: 20px;
}

.logo {
  margin-bottom: 30px;
}

.link {
  display: block;
  color: #fff;
  text-decoration: none;
  margin-bottom: 15px;
}

.link.router-link-active {
  color: #38bdf8;
  font-weight: bold;
}

.content {
  flex: 1;
  padding: 20px;
}
</style>
