<template>
  <div id="home" :style="{ backgroundColor: bgColor }">
    <header>
      <h1>This is my first VueJs project</h1>
    </header>

    <footer></footer>
  </div>
</template>

<script>
export default {
  name: 'HomePage',
  data() {
    return {
      bgColor: '#f0f0f0',
    }
  },
  methods: {
    changeColor() {
      const colors = ['#f0f0f0', '#d1f7d1', '#ffe6e6', '#e0e7ff', '#fff8cc']
      this.bgColor = colors[Math.floor(Math.random() * colors.length)]
    },
  },
}
</script>

<style>
#home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  align-items: center;
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  transition: background-color 0.3s;
}

header {
  margin-top: 60px;
}

button {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 12px 20px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background-color: #2c8f74;
}

footer {
  margin-bottom: 40px;
  color: #666;
  font-size: 14px;
}
</style>
