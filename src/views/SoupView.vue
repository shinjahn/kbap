<template>
  <MenuHeader />
  <SoupBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import SoupBody from '../molecules/SoupBody.vue'


export default {
  name: 'SoupView',
  components: {
    MenuHeader,
    SoupBody,
  }
}
</script>
