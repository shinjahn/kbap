<template>
  <MenuHeader />
  <DrinksBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import DrinksBody from '../molecules/DrinksBody.vue'


export default {
  name: 'DrinksView',
  components: {
    MenuHeader,
    DrinksBody,
  }
}
</script>
