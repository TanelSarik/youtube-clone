<template>
  <aside
    class="column is-2 is-outlined is-dark p-3 mb-2 is-size-5 pl-3"
    style="margin-top: 10px; height: 100vh; overflow-y: auto;"
  >
    <ul>
      <li><button class="button is-white  sidebar-btn ">Home</button></li>
      <li><button class="button is-white sidebar-btn">Shorts</button></li>
      <li><button class="button is-white sidebar-btn">Subscriptions</button></li>
      <li><button class="button is-white sidebar-btn">You</button></li>
      <li><button class="button is-white sidebar-btn">History</button></li>
    </ul>
    <hr>
    <p class="has-text-dark" style="padding-left: 10px;">Explore</p>
    <ul>
      <li><button class="button is-white sidebar-btn">Trending</button></li>
      <li><button class="button is-white sidebar-btn">Music</button></li>
      <li><button class="button is-white sidebar-btn">Gaming</button></li>
      <li><button class="button is-white sidebar-btn">Sport</button></li>
    </ul>
  </aside>
</template>

<style scoped>
.sidebar-btn {

  
  padding-left: 20px;
  
  box-shadow: none;
}

.sidebar-btn:hover {
  background-color: #989696;
  color: #ffffff;
  cursor: pointer;
}
</style>
