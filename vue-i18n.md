## 前言

**Vue-i18n**国际化插件，[[官网地址](https://vue-i18n.intlify.dev/guide/introduction.html)](https://vue-i18n.intlify.dev/guide/introduction.html)，需要9.x版本才能用于Vue3

## 注册

main.js：

```js
const i18n = VueI18n.createI18n({
  locale: 'ja', // set locale 
  fallbackLocale: 'en', // set fallback locale
  messages, // set locale messages
  // If you need to specify other options, you can set other options
  // ...
})
//Install i18n instance to make the whole app i18n-aware
app.use(i18n)
```

我们项目中统一用了SSG批处理了插件：

```js
// https://github.com/antfu/vite-ssg
export const createApp = ViteSSG(
  App,
  { routes, base: import.meta.env.BASE_URL },
  (ctx) => {
    // install all modules under `modules/`
    Object.values(import.meta.glob<{ install: UserModule }>('./modules/*.ts', { eager: true }))
      .forEach(i => i.install?.(ctx))
    ctx.app.use(Previewer)
  },
)
```

## 使用

第一步：

```yaml
//写静态语言，英文locales/es.yml和中文locales/zh-CN.yml，yaml有点像对象的感觉
button:
  about: Acerca de
  back: Atrás
  go: Ir
  home: Inicio
  toggle_dark: Alternar modo oscuro
  toggle_langs: Cambiar idiomas
intro:
  desc: Plantilla de Inicio de Vite Dogmática
  dynamic-route: Demo de ruta dinámica
  hi: ¡Hola, {name}!
  aka: También conocido como
  whats-your-name: ¿Cómo te llamas?
not-found: No se ha encontrado
```

第二步：

```js
//引入方法
const { t } = useI18n()
//模版中使用
<div>{{ t('intro.desc') }}</div>
```

## 怎么在js中使用？

## 怎么修改语言？