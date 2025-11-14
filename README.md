# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default tseslint.config([
  globalIgnores(["dist"]),
  {
    files: ["**/*.{ts,tsx}"],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      ...tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      ...tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      ...tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ["./tsconfig.node.json", "./tsconfig.app.json"],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
]);
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from "eslint-plugin-react-x";
import reactDom from "eslint-plugin-react-dom";

export default tseslint.config([
  globalIgnores(["dist"]),
  {
    files: ["**/*.{ts,tsx}"],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs["recommended-typescript"],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ["./tsconfig.node.json", "./tsconfig.app.json"],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
]);
```

```tsx
const isReadyPreviewVideoSignal = signal(false);

isReadyPreviewVideoSignal.value = true;
const nameSignal = signal("");
async function onBeforeMount() {
  //
  nameSignal.value = "xxx";
}

function Component() {
  // 将 signal 装换为 layout signal
  const isReadyPreviewVideo = useLayoutSignal(isReadyPreviewVideoSignal);

  useBeforeMount(onBeforeMount); // 组件加载前

  useBeforeUnMount(() => {}); // 组件加载后

  useFocusEffect(() => {}); // 页面路由聚焦和失去焦点

  useBeforeRemove(() => {}); // 路由拦截

  const name = useLayoutSignal(name);

  const fullName = `xxx-${name}`;

  useDebug(
    (changed) => {
      // forbidden effect
      console.log(changed.key, changed.value);
    },
    { name, isReadyPreviewVideo }
  );

  return <div>{fullName}</div>;
}

const Home = Component<Props, Ref>((props, ref) => {
  // 将 signal 装换为 layout signal
  const isReadyPreviewVideo = useLayout(isReadyPreviewVideoSignal);

  useBeforeMount(onBeforeMount); // 组件加载前

  useBeforeUnMount(() => {}); // 组件加载后

  useFocusEffect(() => {}); // 页面路由聚焦和失去焦点

  useBeforeRemove(() => {}); // 路由拦截

  const name = useLayout(name);

  const fullName = `xxx-${name}`;

  return (
    <div
      ref={ref}
      onClick={() => {
        name.value = "new name";
      }}
    >
      {fullName}
    </div>
  );
});
```
