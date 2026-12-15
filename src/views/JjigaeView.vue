<template>
  <MenuHeader />
  <JjigaeBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import JjigaeBody from '../molecules/JjigaeBody.vue'


export default {
  name: 'JjigaeView',
  components: {
    MenuHeader,
    JjigaeBody,
  }
}
</script>
