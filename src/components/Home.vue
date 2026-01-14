<template>
  <div class="home-container">
    <section class="player">
      <h2 class="song-title">{{ current.title }} - <span>{{ current.artist }}</span></h2>
      <div class="controls">
        <button class="prev" @click="prev">Prev</button>
        <button class="play" v-if="!isPlaying" @click="play">Play</button>
        <button class="pause" v-else @click="pause">Pause</button>
        <button class="next" @click="next">Next</button>
      </div>
      <div class="seek">
        <div class="current" :class="typeof currentTime === 'number' ? 'visible' : 'hidden'">Current Time: {{ Math.floor(currentTime / 60) }}:{{ Math.floor(currentTime % 60) }}</div>
        <input :class="isPlaying ? 'visible' : 'hidden'" type="range" id="seek" :value="currentTime" :max="this.duration" @mousedown="pause" @mouseup="seek" />
        <div class="length" :class="typeof this.duration === 'number' ? 'visible' : 'hidden'">Song duration: {{ Math.round(this.duration / 60) }}:{{ Math.round(this.duration % 60) }}</div>
      </div>
    </section>
    <section class="playlist">
      <h3>The Playlist</h3>
      <button v-for="song in songs" :key="song" @click="play(song)" :class="(song.src === current.src) ? 'song playing' : 'song'">
        {{ song.title }} - {{ song.artist }}
      </button>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      current: {},
      index: 0,
      isPlaying: false,
      player: new Audio(),
      duration: Number,
      currentTime: String,
      songs:[{
          title: 'Hurricane',
          artist: 'Bob Dylan',
          src: require('@/assets/Bob-Dylan-Hurricane.mp3')
        },
        {
          title: 'Need You Tonight',
          artist: 'INXS',
          src: require('@/assets/INXS-Need-You-Tonight.mp3')
        }
      ],
    }
  },
  methods: {
    play(song) {
      if (typeof song.src !== 'undefined') {
        this.current = song
        this.player.src = this.current.src
      }
      this.player.play()
      this.player.addEventListener('ended', function() {
        this.index++
        if (this.index > this.songs.length - 1) {
          this.index = 0
        }
        this.current = this.songs[this.index]
        this.play(this.current)
      }.bind(this))
      this.isPlaying = true
    },
    pause() {
      this.player.pause()
      this.isPlaying = false
    },
    prev() {
      this.index--
      if (this.index < 0) {
        this.index = this.songs.length - 1
      }
      this.current = this.songs[this.index]
      this.play(this.current)
    },
    next() {
      this.index++
      if (this.index > this.songs.length - 1) {
        this.index = 0
      }
      this.current = this.songs[this.index]
      this.play(this.current)
    },
    updateTime() {
      this.currentTime = this.player.currentTime
    },
    seek(e) {
      this.currentTime = e.target.value
      this.play(this.current)
      this.player.currentTime = Number(this.currentTime)
    }
  }
}
</script>

<style scoped>
.home-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.player {
  background-color: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
  text-align: center;
}

.song-title {
  font-size: 24px;
  margin-bottom: 20px;
  color: #333;
}

.controls {
  margin-bottom: 20px;
}

.controls button {
  margin: 0 10px;
  padding: 10px 20px;
  background-color: #4CAF50;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}

.controls button:hover {
  background-color: #45a049;
}

.seek {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
}

.seek div {
  font-size: 14px;
  color: #666;
  min-width: 120px;
}

.seek input {
  flex: 1;
  margin: 0 20px;
}

.playlist {
  background-color: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}

.playlist h3 {
  margin-bottom: 15px;
  color: #333;
}

.song {
  display: block;
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  text-align: left;
  font-size: 16px;
}

.song:hover {
  background-color: #e8f5e9;
}

.song.playing {
  background-color: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.visible {
  visibility: visible;
}

.hidden {
  visibility: hidden;
}
</style>
