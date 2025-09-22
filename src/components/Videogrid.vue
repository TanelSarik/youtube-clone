<template>
  <div class="columns is-multiline is-centered" id="video-grid">
    <VideoItem
      v-for="(video, index) in filteredVideos"
      :key="index"
      :title="video.title"
      :views="video.views"
      :img="video.img"
    />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import VideoItem from './VideoItem.vue'

const props = defineProps(['category'])
  
  const videos = [
    
    { title: "Funny  Video", views: "1M views • 1 day ago", img: "https://picsum.photos/200/300" },
    { title: " Bear Video", views: "1M views • 1 day ago", img: "https://picsum.photos/200/303" },
    { title: " Adventures", views: "500K views • 2 days ago", img: "https://picsum.photos/200/302" },
    { title: "Another  Video", views: "300K views • 5 days ago", img: "https://picsum.photos/200/301" },
    
    
    
    { title: "Tech Reviews", views: "800K views • 3 days ago", img: "https://picsum.photos/200/301" },
    { title: "Travel Vlog", views: "2M views • 1 week ago", img: "https://picsum.photos/204/301" },
    { title: "Cooking Show", views: "900K views • 2 weeks ago", img: "https://picsum.photos/203/301" },
    { title: "Gaming Highlights", views: "1.2M views • 5 days ago", img: "https://picsum.photos/201/301" },
    
    
    { title: "DIY Crafts", views: "700K views • 4 days ago", img: "https://picsum.photos/201/308" },
    { title: "Movie Trailers", views: "5M views • 2 days ago", img: "https://picsum.photos/201/307" },
    { title: "Workout Routine", views: "600K views • 1 week ago", img: "https://picsum.photos/201/306" },
    { title: "Art Time-lapse", views: "850K views • 3 days ago", img: "https://picsum.photos/201/305" }
  ]
  const filteredVideos = computed(() => {
  if (props.category === 'All') return videos
  return videos.filter(v => v.category === props.category)
})
</script>
  