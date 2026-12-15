<template>
  <MenuHeader />
  <SmallPlatesBody />
</template>

<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import SmallPlatesBody from '../molecules/SmallPlatesBody.vue'


export default {
  name: 'SmallPlatesView',
  components: {
    MenuHeader,
    SmallPlatesBody,
  }
}
</script>