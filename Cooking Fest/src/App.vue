<script setup>
import TicKets from './components/TicKets.vue';
import FestHeader  from './components/FestHeader.vue';

// import TicketComponent from './components/TicketComponent.vue';
</script>

<template>
  <!-- <TicketComponent/> -->
   
  <FestHeader/>
   <TicKets/>
   
</template>

<style scoped>

/* HEADER STYLING */
.header {
  width: 100%;
  background: #ffffff;
  border-bottom: 1px solid #ddd;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
  padding: 12px 0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-container {
  max-width: 1200px;
  margin: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 25px;
}

/* Logo Section */
.logo h2 {
  color: #2c2c2c;
  font-size: 1.6rem;
  font-weight: 600;
}

/* Navigation */
.nav {
  display: flex;
  gap: 25px;
}

.nav-link {
  text-decoration: none;
  color: #444;
  font-size: 1rem;
  transition: 0.2s ease;
}

.nav-link:hover {
  color: #000;
  text-decoration: underline;
}

/* Responsive Navbar */~

@media (max-width: 600px) {
  .header-container {
    flex-direction: column;
    gap: 10px;
  }

  .nav {
    gap: 15px;
  }
}
</style>
