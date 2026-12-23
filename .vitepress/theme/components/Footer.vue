<template>
  <footer id="main-footer" class="main-footer">
    <div class="footer-content">
      <div class="copyright">
        <span class="time">© {{ thisYear }} By </span>
        <a :href="theme.siteMeta.author.link" class="author link" target="_blank">
          {{ theme.siteMeta.author.name }}
        </a>
        <SystemStatus v-if="statusPageUrl" />
      </div>
      <div class="meta">
        <!--
        <a class="power link" href="https://vitepress.dev/" target="_blank">
          <span class="by">Powered by</span>
          <span class="name">VitePress</span>
        </a>
        <a class="theme link" href="https://github.com/imsyy/vitepress-theme-curve" target="_blank">
          <span class="name">主题</span>
        </a>
        -->
        <a
          v-if="theme.tenYear?.enable"
          class="wormhole link"
          href="https://www.foreverblog.cn/go.html"
          target="_blank"
          rel="noopener noreferrer"
          title="虫洞 · 随机访问十年之约成员博客"
        >
          <img :src="wormholeImage" alt="十年之约虫洞" />
        </a>
        <a
          v-if="theme.footer.buyMeACoffee"
          class="coffee link"
          :href="theme.footer.buyMeACoffee"
          target="_blank"
          rel="noopener noreferrer"
        >
          <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="currentColor"
            stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M7 3v2m4-2v2m4-2v2M3 9h14v5a6 6 0 0 1-6 6H9a6 6 0 0 1-6-6zM17 9h2a3 3 0 0 1 0 6h-2" />
          </svg>
          <span class="name">Buy Me a Coffee</span>
        </a>
        <a
          class="cc link"
          href="https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans"
          target="_blank"
        >
          <i class="iconfont icon-line" />
          <i class="iconfont icon-by-line" />
          <i class="iconfont icon-nc-line" />
          <i class="iconfont icon-nd-line" />
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { storeToRefs } from "pinia";
import { mainStore } from "@/store";
import SystemStatus from "@/components/SystemStatus.vue";

const store = mainStore();
const { theme } = useData();
const { footerIsShow, themeValue } = storeToRefs(store);

// Keep the server-rendered and pre-hydration badge stable, then follow the active theme.
const isMounted = ref(false);
const wormholeImage = computed(() =>
  isMounted.value && themeValue.value === "dark"
    ? "https://www.foreverblog.cn/assets/logo/wormhole_v2_light.webp"
    : "https://www.foreverblog.cn/assets/logo/wormhole_v2_dark.webp",
);

// 视窗监听器
const observer = ref(null);

// Keep the SSR output stable; update it only after the client has hydrated.
const statusPageUrl = import.meta.env.VITE_BETTER_STACK_STATUS_PAGE_URL;
const thisYear = ref(Number(theme.value.since.slice(0, 4)));

// 监听页脚视窗
const isShowFooter = () => {
  const footerDom = document.getElementById("main-footer");
  if (!footerDom) return false;
  if (observer.value) observer.value?.disconnect();
  observer.value = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      footerIsShow.value = entry.isIntersecting ? true : false;
    });
  });
  // 添加监视器
  observer.value?.observe(footerDom);
};

onMounted(() => {
  thisYear.value = new Date().getFullYear();
  isMounted.value = true;
  isShowFooter();
});

onBeforeUnmount(() => {
  if (observer.value) observer.value?.disconnect();
});
</script>

<style lang="scss" scoped>
.main-footer {
  display: flex;
  margin-top: 1rem;
  padding: 1rem 0;
  background-color: var(--main-card-background);
  border-top: 1px solid var(--main-card-border);
  overflow: hidden;
  animation: show 0.3s backwards;
  transition:
    color 0.3s,
    border 0.3s,
    background-color 0.3s;
  .footer-content {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 1rem;
    color: var(--main-font-color);
    line-height: 1;
    min-height: 32px;
    .copyright {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.1rem;

      .time {
        display: inline-flex;
        align-items: center;
      }

      .icp {
        .iconfont {
          font-size: 20px;
          opacity: 0.6;
        }
      }
     // .upyun {
      //  .iconfont {
      //    font-size: 20px;
      //    font-weight: normal;
      //  }
    //  }
    }
    .meta {
      display: flex;
      flex-direction: row;
      align-items: center;
      .power {
        margin-right: 4px;
        .by {
          font-weight: normal;
          opacity: 0.8;
          margin-right: 6px;
        }
      }
      .coffee {
        gap: 6px;
        margin-right: 4px;
      }
      .cc {
        .iconfont {
          margin: 0 2px;
          font-weight: normal;
        }
      }
      .wormhole {
        padding: 3px 8px;
        img {
          display: block;
          width: auto;
          height: 32px;
        }
      }
    }
    .link {
      display: inline-flex;
      flex-direction: row;
      align-items: center;
      font-weight: bold;
      text-overflow: ellipsis;
      overflow: hidden;
      white-space: nowrap;
      padding: 8px;
      margin: 0 2px;
      height: 38px;
      border-radius: 12px;
      transition:
        color 0.3s,
        background-color 0.3s;
      cursor: pointer;
      .iconfont {
        font-size: 22px;
        margin-right: 4px;
        transition: color 0.3s;
      }
      &:hover {
        color: var(--main-color);
        background-color: var(--main-color-bg);
        .iconfont {
          color: var(--main-color);
        }
      }
    }
    @media (max-width: 768px) {
      font-size: 14px;
      justify-content: center;
      .meta > :not(.coffee) {
        display: none;
      }
      .copyright {
        .time,
        .author {
          display: none;
        }
      }
    }
    @media (max-width: 420px) {
      .copyright {
        .icp {
          .iconfont {
            display: none;
          }
        }
      }
    }
  }
}
</style>
