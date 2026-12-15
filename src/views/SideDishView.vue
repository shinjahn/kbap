<template>
  <MenuHeader />
  <SideDishBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import SideDishBody from '../molecules/SideDishBody.vue'


export default {
  name: 'SideDishView',
  components: {
    MenuHeader,
    SideDishBody,
  }
}
</script>
