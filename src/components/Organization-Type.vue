<script setup>
  import organizationtype from "@/data/organization-Type.json";
</script>

<template>
  <tbody>

    <!-- Title -->
    <tr class="title2">
      <td>Organization Type</td>
    </tr>
    <!-- //Title -->

    <!-- List -->
    <tr v-for="(item, index) in organizationtype" :key="index" class="pinkrow">
      <td>
        » <a href="#" style="color: #000; text-decoration: none;">{{ item.title }}</a>
        &nbsp;({{ item.count }})
      </td>
    </tr>
    <!-- //List -->

  </tbody>
</template>