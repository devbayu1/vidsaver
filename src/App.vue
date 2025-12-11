<script setup>
import { ref, computed } from "vue";
import axios from "axios";

// --- STATE ---
const videoUrl = ref("");
const loading = ref(false);
const error = ref(null);
const dataResult = ref(null);

// --- FUNCTION FETCH DATA ---
const fetchVideo = async () => {
  if (!videoUrl.value) {
    error.value = "Silakan masukkan link video terlebih dahulu.";
    return;
  }

  let cleanUrl = videoUrl.value.trim();
  if (!/^https?:\/\//i.test(cleanUrl)) {
    cleanUrl = `https://${cleanUrl}`;
  }

  loading.value = true;
  error.value = null;
  dataResult.value = null;

  const LARAVEL_API_URL = "https://gidigood.com/api/video-proxy";

  const options = {
    method: "POST",
    url: LARAVEL_API_URL,
    data: { url: cleanUrl },
  };

  try {
    const response = await axios.request(options);
    if (response.data && !response.data.error) {
      dataResult.value = response.data;
    } else {
      error.value = "Video tidak ditemukan, pastikan akun tidak diprivate.";
    }
  } catch (err) {
    console.error("Error Fetching:", err);
    error.value = err.response?.data?.message || "Terjadi kesalahan koneksi ke API.";
  } finally {
    loading.value = false;
  }
};

// --- COMPUTED PROPERTIES ---
const sourceName = computed(() => {
  if (!dataResult.value) return "";
  return dataResult.value.source ? dataResult.value.source.toUpperCase() : "VIDEO";
});

const downloadLinkVideo = computed(() => {
  if (!dataResult.value || !dataResult.value.medias) return null;
  const medias = dataResult.value.medias;

  // TikTok Logic
  const tiktokHD = medias.find((m) => m.quality === "hd_no_watermark");
  if (tiktokHD) return tiktokHD;
  const tiktokNoWM = medias.find((m) => m.quality === "no_watermark");
  if (tiktokNoWM) return tiktokNoWM;

  // Youtube Logic
  if (sourceName.value === "YOUTUBE") {
    const mp4Videos = medias.filter((m) => m.type === "video" && m.ext === "mp4");
    mp4Videos.sort((a, b) => (b.width || 0) - (a.width || 0));
    if (mp4Videos.length > 0) return mp4Videos[0];
  }

  // General Logic
  return medias.find((m) => m.type === "video");
});

const downloadLinkAudio = computed(() => {
  if (!dataResult.value || !dataResult.value.medias) return null;
  const medias = dataResult.value.medias;
  const audios = medias.filter((m) => m.type === "audio");

  if (sourceName.value === "YOUTUBE") {
    const m4a = audios.find((m) => m.ext === "m4a" || m.extension === "m4a");
    if (m4a) return m4a;
  }
  return audios[0];
});

const videoButtonLabel = computed(() => {
  const video = downloadLinkVideo.value;
  if (!video) return "Download Video";
  if (video.quality && video.quality !== "hd_no_watermark" && video.quality !== "no_watermark") {
    return `Download Video (${video.quality})`;
  }
  return `Download Video (${video.extension || video.ext || "MP4"})`;
});
</script>

<template>
  <div class="page-wrapper">
    <main class="container">
      <hgroup style="text-align: center; margin-top: 3rem; margin-bottom: 2rem">
        <h1>Vidsaver</h1>
        <h2>TikTok, Instagram, YouTube & Lainnya.</h2>
      </hgroup>

      <article>
        <form @submit.prevent="fetchVideo">
          <label for="url">Paste Link Video</label>
          <div class="grid">
            <input type="url" id="url" v-model="videoUrl" placeholder="Tempel link di sini..." required :aria-invalid="error ? 'true' : undefined" />
            <button type="submit" :aria-busy="loading" :disabled="loading">
              {{ loading ? "Memproses..." : "Download" }}
            </button>
          </div>
          <small v-if="error" style="color: #c62828">{{ error }}</small>
        </form>
      </article>

      <article v-if="dataResult" class="result-card">
        <header>
          <strong>{{ sourceName }} DITEMUKAN</strong>
        </header>

        <div class="grid">
          <div>
            <img :src="dataResult.thumbnail" alt="Thumbnail" style="width: 100%; border-radius: 8px; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1)" />
            <div style="margin-top: 0.5rem; font-size: 0.8rem; text-align: center; opacity: 0.7" v-if="dataResult.like_count">
              ❤️ {{ dataResult.like_count }} Likes
            </div>
          </div>

          <div style="display: flex; flex-direction: column; justify-content: center">
            <h4 v-if="dataResult.author" style="margin-bottom: 0.5rem">@{{ dataResult.author }}</h4>
            <h4 v-else style="margin-bottom: 0.5rem">{{ sourceName }} Video</h4>

            <div
              style="
                max-height: 100px;
                overflow-y: auto;
                margin-bottom: 1.5rem;
                font-size: 0.9rem;
                color: var(--muted-color);
                border-left: 3px solid var(--primary);
                padding-left: 10px;
              "
            >
              {{ dataResult.title }}
            </div>

            <div class="actions">
              <a v-if="downloadLinkVideo" :href="downloadLinkVideo.url" target="_blank" role="button" style="width: 100%; margin-bottom: 0.5rem">
                📹 {{ videoButtonLabel }}
              </a>

              <a v-if="downloadLinkAudio" :href="downloadLinkAudio.url" target="_blank" role="button" class="secondary" style="width: 100%">
                🎵 Download Audio ({{ downloadLinkAudio.extension || downloadLinkAudio.ext || "MP3" }})
              </a>
            </div>
          </div>
        </div>
      </article>
    </main>

    <footer class="container">
      <small style="display: block; margin-bottom: 1.5rem">
        <strong>Disclaimer:</strong> Website ini adalah alat bantu independen dan tidak terafiliasi dengan TikTok, Instagram, YouTube, atau platform
        lainnya. Hak cipta konten sepenuhnya milik pembuat aslinya. Jika video tidak bisa didownload, mohon maaf atas keterbatasan layanan ini.
      </small>

      <div class="footer-links">
        <a href="https://gidigood.com" target="_blank" role="button" class="outline contrast btn-footer">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="20"
            height="20"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path>
            <polyline points="9 22 9 12 15 12 15 22"></polyline>
          </svg>
          Home
        </a>

        <a href="http://lynk.id/bayuuindraa_/s/aVAZZg2" target="_blank" role="button" class="outline btn-footer btn-coffee">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="20"
            height="20"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M18 8h1a4 4 0 0 1 0 8h-1"></path>
            <path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"></path>
            <line x1="6" y1="1" x2="6" y2="4"></line>
            <line x1="10" y1="1" x2="10" y2="4"></line>
            <line x1="14" y1="1" x2="14" y2="4"></line>
          </svg>
          Traktir Kopi
        </a>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.page-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main.container {
  flex: 1;
  max-width: 700px;
  padding-bottom: 2rem;
}

footer {
  text-align: center;
  padding: 2rem 0;
  margin-top: auto;
  border-top: 1px solid var(--muted-border-color);
  color: var(--muted-color);
}

/* Styling Layout Tombol Footer */
.footer-links {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap; /* Agar responsif di HP kecil */
}

.btn-footer {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
}

/* Styling Khusus Tombol Kopi (Sedikit warna emas/orange) */
.btn-coffee {
  color: #ffb703;
  border-color: #ffb703;
}
.btn-coffee:hover {
  background-color: #ffb703;
  color: #fff;
  border-color: #ffb703;
}

.result-card {
  animation: slideUp 0.4s ease-out;
}
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

::-webkit-scrollbar {
  width: 5px;
}
::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 5px;
}
</style>
