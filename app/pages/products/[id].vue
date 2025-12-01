<template>
  <div>
    <p>Product Details for {{ id }}</p>
    <p>
      Lorem ipsum dolor sit amet consectetur adipisicing elit. Esse nobis
      cupiditate pariatur error labore magni!
    </p>
  </div>
</template>

<script setup>
const { id } = useRoute().params;
</script>

<style lang="scss" scoped></style>
