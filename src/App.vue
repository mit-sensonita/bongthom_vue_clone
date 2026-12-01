<script setup>

import Left from './components/Left.vue';
import Right from './components/Right.vue';
import bar1 from './components/bar1.vue';
import bar2 from './components/bar2.vue';
import HeaderNita from './components/HeaderNita.vue';
import FooterNita from './components/FooterNita.vue';

</script>

<template>
  <div class="bigbox">

    <!-- Header -->
    <HeaderNita/>
    <!-- //Header -->

    <!-- Navigation Bar -->
    <bar1/>
    <bar2/>
    <!-- //Navigation Bar -->

    <!-- Main Content -->
    <table class="midtable">
      <tr>
        <!-- Left Sidebar -->
        <Left/>
        <!-- //Left Sidebar -->

        <!-- Right Content -->
        <Right/>
        <!-- //Right Content -->
      </tr>
    </table>
    <!-- //Main Content -->

    <!-- Footer -->
    <FooterNita/>
    <!-- //Footer -->

  </div>
   
</template>