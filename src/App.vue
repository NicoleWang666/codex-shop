<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)
const closeMenu = () => { menuOpen.value = false }

const dishes = [
  { number: '01', name: '松露金汤花胶鸡', ingredients: '老母鸡 · 黄花胶 · 有机南瓜', price: '¥66', imageClass: 'photo-one', featured: true },
  { number: '02', name: '青花椒炭烤乳鸽', ingredients: '陈皮酱 · 青花椒 · 时蔬', price: '¥88', imageClass: 'photo-two' },
  { number: '03', name: '桂花酒酿冰汤圆', ingredients: '糯米 · 桂花蜜 · 手工酒酿', price: '¥38', imageClass: 'photo-three' },
]
</script>

<template>
  <div class="topbar">本季限定 · 初秋食单已上线 <a href="#menu" @click="closeMenu">探索新菜单 →</a></div>
  <header class="nav">
    <a class="brand" href="#home" @click="closeMenu"><span>SHIGUANG</span><strong>拾光食堂</strong></a>
    <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-label="打开菜单" @click="menuOpen = !menuOpen">☰</button>
    <nav :class="{ open: menuOpen }">
      <a href="#menu" @click="closeMenu">今日菜单</a><a href="#story" @click="closeMenu">关于我们</a><a href="#visit" @click="closeMenu">到店指南</a>
      <a class="nav-book" href="#reserve" @click="closeMenu">预约座位 <span>↗</span></a>
    </nav>
  </header>

  <main id="home">
    <section class="hero">
      <div class="hero-copy"><p class="eyebrow">SEASONAL CHINESE KITCHEN</p><h1>把四季，<br /><em>绽放眼前。</em></h1><p class="hero-text">取一地当令好物，循一席自在节奏。<br />在城市一隅，吃一顿有温度的饭。</p><div class="hero-actions"><a class="button button-dark" href="#reserve">立即订座 <span>→</span></a><a class="text-link" href="#menu">查看菜单 <span>↓</span></a></div></div>
      <div class="hero-image"><div class="image-caption"><span>01</span><p>秋日午后<br />一席鲜味</p></div></div><div class="side-note">OPEN EVERY DAY · 11:00 — 22:00</div>
    </section>

    <section id="menu" class="menu-section">
      <div class="section-heading"><p class="eyebrow">OUR FAVORITES</p><h2>今日，吃点好的</h2><p>跟着时令挑选的三道招牌，也是我们想分享给你的日常。</p></div>
      <div class="dish-grid"><article v-for="dish in dishes" :key="dish.number" class="dish"><div class="dish-photo" :class="dish.imageClass"><span v-if="dish.featured">季节限定</span></div><div class="dish-info"><div><p class="dish-number">{{ dish.number }}</p><h3>{{ dish.name }}</h3><p>{{ dish.ingredients }}</p></div><strong>{{ dish.price }}</strong></div></article></div>
      <a class="all-menu" href="#reserve">查看完整菜单 <span>→</span></a>
    </section>

    <section id="story" class="story"><div class="story-photo"></div><div class="story-copy"><p class="eyebrow">OUR PHILOSOPHY</p><h2>一饭一蔬，<br />皆有来处。</h2><p>我们相信，食物该有清楚的来处，也该有自然的味道。每周与附近的农场、渔港和小作坊相见，把最新鲜的时节带回厨房。</p><p>不急着定义菜系，只认真做好眼前的一餐。</p><a class="text-link" href="#visit">了解拾光 <span>→</span></a></div><div class="circle-text">FROM THE FIELD · TO THE TABLE · </div></section>
    <section id="reserve" class="reserve"><p class="eyebrow">MAKE A RESERVATION</p><h2>留一张桌子，<br />等你慢慢吃饭。</h2><a class="button button-light" href="tel:021-55667788">预约座位 <span>→</span></a><p class="reserve-note">或致电 021 5566 7788</p></section>
  </main>

  <footer id="visit"><div class="footer-brand"><span>SHIGUANG</span><strong>拾光食堂</strong></div><div><p class="footer-label">营业时间</p><p>周一至周日 11:00 — 22:00</p></div><div><p class="footer-label">餐厅地址</p><p>上海市静安区愚园路 1088 号</p></div><div class="social"><a href="#home">小红书</a><a href="#home">微信</a><a href="#home">Instagram</a></div><p class="copyright">© 2024 SHIGUANG KITCHEN</p></footer>
</template>
