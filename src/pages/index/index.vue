<template>
  <view class="bg-wheat-50 relative min-h-screen z-10 overflow-hidden home-page">
    <view class="relative mx-auto mt-5 flex w-fit flex-col items-center space-y-8 text-center">
      <view class="z-30 block pl-10 w-3xs"
        :style="{
          transform: `translateY(-${Math.min(scrollY * 1, 200)}px)`,
          opacity: Math.max(0, 1 - scrollY / 500),
        }"
      >
        <image alt="" src="@/assets/logo-see.svg" />
      </view>
    </view>
    <search-bar class="relative w-xs sm:w-sm md:w-md" :on-search="goSearch" />
    <WordsDeck />
    <Footer />
  </view>
</template>

<script setup lang="ts">
import Taro, {usePageScroll, useShareAppMessage, useShareTimeline} from "@tarojs/taro";
import { ref } from 'vue'
import Footer from '@/components/Footer/index.vue';
import SearchBar from '@/components/SearchBar/index.vue';
import WordsDeck from '@/components/WordsDeck/index.vue'
import './index.styl'
import {sourceUrl} from "@/utils/utils";



const scrollY = ref(0);

usePageScroll(({ scrollTop }) => {
  scrollY.value = scrollTop;
});

const goSearch = (value) => {
  Taro.navigateTo({
    url: `/pages/search/index?q=${value}`,
  })
}

useShareAppMessage((res) => {

  // res.from 可区分分享来源：'button' 或 'menu'
  if (res.from === 'button') {
    console.log('来自页面内分享按钮', res.target)
  }

  return {
    title: '米时典 SeeDict | 福州话词典',
    path: `/pages/index/index`,
    imageUrl: `${sourceUrl}/images/miniapp-cover.webp`,
  }
})
useShareTimeline((res) => {
  // res.from 可区分分享来源：'button' 或 'menu'
  if (res.from === 'button') {
    console.log('来自页面内分享按钮', res.target)
  }

  return {
    title: '米时典 SeeDict | 福州话词典',
    imageUrl: `${sourceUrl}/images/miniapp-cover.webp`
  }
})
</script>
