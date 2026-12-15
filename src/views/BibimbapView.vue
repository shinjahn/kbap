<template>

  <MenuHeader />
  <BibimbapBody />

</template>


<script>
import MenuHeader from '../molecules/MenuHeader.vue'
import BibimbapBody from '../molecules/BibimbapBody.vue'

export default {
  name: 'BibimbapView',  
  components: {
    MenuHeader,
    BibimbapBody,
  }
}
</script>
