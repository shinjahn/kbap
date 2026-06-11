<template>
  <div class="background-curtain">
    
    <div class="whole-grid-container">

      <div class="top-container">
        <div class="resto-name">
          <h1>K-Bap House</h1>
        </div>
      </div>

      <div class="body-grid-container">

        <div class="left-container">

          <div class="left-top-container">
            <div class="left-top-text">
              <p>We Put The Good</p>
              <p>In Every Meal</p>

              <div class="left-top-sub-text">
                <p>Lunch  Dinner</p>
              </div>

            </div>
          </div>

          <div class="left-bottom-container">
            <div>
              <img class="left-bottom-pics" src="../assets/KimbapDetail.jpg">
            </div>
          </div>

          <div class="left-menu-button">
            <router-link to="/menu"> 
              <button class="menu-button">View Menu</button>
            </router-link>
          </div>
        </div>


        <div class="slider-container">
          <div id="slider">
            <figure>
              <img src="../assets/BibimbapBeefBulgogi.jpg">
              <img src="../assets/BulgogiBowlChicken.jpg">
              <img src="../assets/Chapchae.jpg"> 
              <img src="../assets/TempuraComboShrimpVeggie.jpg">
              <img src="../assets/BibimbapBeefBulgogi.jpg">
            </figure>
          </div>
        </div>

      </div>
    </div>
  </div>

  <div class="open-hours">
      <p>Open Monday - Friday: 11am to 7pm</p>
      <p>Saturday: 11am to 6pm</p>
  </div>

  <div class="footer-grid-container">
    <div class="footer-left-text">
      <p>121 Congressional Ln. Suite 105</p>
      <p>Rockville, MD 20852</p>
      <p>(240) 760-1112</p>
    </div>

    <div class="footer-right-text">
      <p>Copy Right reserved </p>
      <p>for K-Bap House</p>
    </div>
  </div>

  <router-view/>
  
</template>
  
<script>

  export default {
    name: 'HomeBody'
  }

</script>
  
<style scoped>

/* for desktop */
@media (min-width:701px) {

  .background-curtain {
    background-image: url('../assets/PinkPastel.jpg');
    background-size: cover;
    background-position: center;
    justify-content: center;
    height: 80vw;
    width: 100%;
    display: flex;
    margin-bottom: 1vw;
  }

  .whole-grid-container {
    display: grid;
    grid-template-rows: 1fr 8fr;
  }

  .resto-name {
    text-align: center;
    font-size: 3vw;
    font-weight: bold;
    font-style: italic;
    min-width: 80%;
    height: 10vw;
    color: rgb(63, 3, 3);
  }

  .body-grid-container {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
  }

  .left-container {
    display: grid;
    grid-template-rows: 1fr 2.5fr;
    margin-right: 2vw;
  }


  .left-top-text {
    width: 40vw;
    height: 15vw;
    text-align: center;
    font-style: italic;
    font-weight: bold;
    font-size: 2rem;
    line-height: 1vw;
    margin-top: 4vw;
    margin-bottom: 1vw;

  }

  .left-top-sub-text {
    text-align: center;
    font-style: italic;
    font-weight: bold;
    font-size: 1.7rem;
    line-height: 1vw;
    color: rgb(63, 3, 3);
  }

  .left-bottom-pics {
    width: 37vw;
    height: 32vw;
    border: 5px solid #fff;
    box-shadow: 0 0 10px 3px rgba(0, 0, 0, 0.5);
    margin-left: 1.5vw;
  }

  .left-menu-button{
    margin-top: -11vw;
  }

  .menu-button {
    cursor: pointer;
    text-align: center;
    background-color:  rgb(63, 3, 3);
    color: white;
    width: 20vw;
    height: 4vw;
    font-size: 1.5rem;
    font-weight: bold;
    line-height: 2vw;
    border: 2px solid gray;
  }

  .slider-container{
    display: flex;
    place-items: center;
    width: 100%;
    height: 60vw;
    min-height: 30vw;
    margin-top: 2vw;
    border: 2px solid gray;
    transform: translate (-50%, -50%);
  }  

  .slider-container img{
    width: 100%;
    height: 60vw;
    object-fit: cover;
  }

  #slider {
    overflow: hidden;
  }

  #slider figure {
    position: relative;
    width: 500%;
    margin: 0;
    animation: 20s slider infinite;
  } 

  #slider figure img {
    float: left;
    width: 20%;
  }

 @keyframes slider {
    0% {left: 0;}
    20% {left: 0;}
    25% {left: -100%;}
    45% {left: -100%;}
    50% {left: -200%;}
    70% {left: -200%;}
    75% {left: -300%;}
    95% {left: -300%;}
    100% {left: -400%;}
 }

  .open-hours {
    text-align: center;
    font-size: 2.5vw;
    font-weight: bold;
    font-style: italic;
    line-height: 0.5rem;
    width: 100%;
    height: 10vw;
    margin-top: 5vw;
    color: rgb(63, 3, 3);
  }

  .footer-grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    margin-top: -1vw;
    background-color:  rgb(188,143,143);
  }

 .footer-left-text {
    text-align: left;
    justify-content: left;
    color: white;
    font-style: optima;
    line-height: 0.3rem;
    font-size: 1.2rem;
    font-weight: bold;;
    margin-top: 0.5vw;
    margin-left: 1vw;
  }

 .footer-right-text {
    text-align: right;
    justify-content: right;
    color: white;
    font-style: optima;
    font-weight: bold;
    font-size: 1rem;
    line-height: 0.1rem;
    margin-top: 0.3vw;
    margin-right: 1vw;
  }

}


/* for Phone */
@media (max-width:700px) {

  .resto-name {
    text-align: center;
    font-size: 4vw;
    color: darkblue;
    margin-top: -7vw;
  }

  .left-top-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    font-size: 4vw;
    font-weight: bold;
    line-height: 0.7vw;
    margin-top: 1vw;
    margin-bottom: 2rem;
    height: auto;
  }

  .left-top-sub-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    font-size: 4vw;
    height: auto;
    margin-top: 2rem;
    justify-content: top left;
  }

  .left-bottom-pics {
    width: 25rem;
    height: 15rem;
  
  }

  .menu-button {
    cursor: pointer;
    text-align: center;
    color: darkblue;
    background-color: lightblue;
    font-style: optima;
    font-size: 1.2rem;
    font-weight: bold;
    height: auto;
    justify-content: top left;
    margin-top: 1rem;
    margin-bottom: 1.5rem;
  }



  .slider-container {
    display: flex;
    width: 25rem;
    height: 15rem;
    margin: auto;
    transform: translate (-50%, -50%);
  }  

  #slider {
    overflow: hidden;
  }

  #slider figure {
    position: relative;
    width: 500%;
    margin: 0;
    animation: 20s slider infinite;
  } 

  #slider figure img {
    float: left;
    width: 20%;
  }

 @keyframes slider {
    0% {left: 0;}
    20% {left: 0;}
    25% {left: -100%;}
    45% {left: -100%;}
    50% {left: -200%;}
    70% {left: -200%;}
    75% {left: -300%;}
    95% {left: -300%;}
    100% {left: -400%;}
 }

  .open-hours {
    text-align: center;
    font-size: 4vw;
    font-weight: bold;
    color: darkblue; 
  }

 .footer-left-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    height: auto;
    font-size: 3.5vw;
    line-height: 0.3rem;
    font-weight: bold;
  }

 .footer-right-text {
    text-align: center;
    color: darkblue;
    font-style: optima;
    font-size: 3vw;
    line-height: 0.3rem;
    margin-top: 2rem;
  }
}

</style>

