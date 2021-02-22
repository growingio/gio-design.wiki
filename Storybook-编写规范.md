## 目录结构

主要包含两个文件：`Docs 文档` 和 `Stories 故事集`。

```bash
$ tree -L 1 loading
loading
├── Loading.mdx
├── Loading.stories.tsx
├── Loading.tsx
├── __test__
├── index.tsx
├── interface.ts
└── style
```

* Docs 文档：`Loading.mdx`
* Stories 故事集：`Loading.stories.tsx`

## Docs 文档

文档主要包含以下几部分：

* 标题和子标题
* 使用规范
* 参数说明
* 代码演示

### 标题和子标题

`标题` 直接是组件的英文名称和中文名称，用 `Markdown` 的一级标题语法，`子标题` 使用 `Storybook` 的 `Subtitle` 组件。

示例：

```mdx
# Loading 加载中

<Subtitle>用于页面和区块的加载中状态。</Subtitle>
```

### 使用规范

`使用规范`使用 `Markdown` 的二级标题语法，主要描述组件的各种使用场景。

示例：

```markdown
## 使用规范

1. 如果 Loading 是由按钮触发的，请将 Loading 放置在按钮中，然后在 Loading 可见时禁用该按钮。
2. 如果页面的仅一部分显示新内容或正在更新，则将 Loading 放置在页面的该部分中。
3. 仅在预期等待的时间超过 1S 时显示 Loading 。
```

### 参数说明

`参数说明`使用 `Markdown` 的二级标题语法，使用 `Storybook` 的 `ArgsTable` 展示组件的 `Props` 类型。

示例：

```mdx
## 参数说明

<ArgsTable of={Loading} />
```

### 代码演示

用 `Story` 来展示组件的各种使用场景，每种场景对应一个 `Story`。
主要提供场景的描述和 `Story` 链接，场景名称使用 `Markdown` 的三级标题，`Story` 链接使用相对链接。

示例：

```mdx
### 默认

默认显示状态，可通过 Controls 来控制各种属性。

[Example](/?path=/story/basic-components-loading--default)
```

## Stories 故事集

每个组件都有一个默认的 `Story`，使用 `Props` 的默认值，然后可通过 `Storybook` 的 `Controls` 来修改 `Props` 值，来查看各种样式。

### 默认故事

示例：

```typescript
const Template: Story<LoadingProps> = (args) => <Loading {...args} />;

export const Default = Template.bind({});
Default.args = {
  loading: true,
  titlePosition: 'right',
};
```

### 自定义故事

只要返回 `Story` 类型值即可，如果为 `Story` 设置了 `Props` 类型，在 `Controls` 面板即可控制这些 `Props`。

示例：

```typescript
interface DelayProps {
  delay: number;
}

const DelayTemplate: Story<DelayProps> = (args) => {
  const { delay } = args;
  const [loading, setLoading] = React.useState(true);
  return (
    <>
      <Loading titlePosition="right" loading={loading} delay={delay}>
        {defaultTabs}
      </Loading>
      <br />
      <Button onClick={() => setLoading(!loading)}>click me</Button>
    </>
  );
};
export const Delay = DelayTemplate.bind({});
Delay.args = {
  delay: 1000,
};
```

### 组件设计稿

为了方便开发效果和设计对比，集成了 `storybook-addon-designs` 插件，可以在 Storybook 网站上直接预览设计稿。

集成方式如下：
```typescript
import { withDesign } from 'storybook-addon-designs';

export default {
  title: 'Basic Components/Loading',
  component: Loading,
  decorators: [withDesign],
  parameters: {
    design: {
      type: 'figma',
      url: 'https://www.figma.com/file/kP3A6S2fLUGVVMBgDuUx0f/GrowingIO-Design-Components?node-id=889%3A1142',
      allowFullscreen: true,
    },
    docs: {
      page: Docs,
    },
  },
} as Meta;
```

如果某个 Story 有单独的样式，它的设计稿也可以单独设置：

```typescript
Indicator.story = {
  parameters: {
    design: {
      url: 'https://www.figma.com/file/kP3A6S2fLUGVVMBgDuUx0f/GrowingIO-Design-Components?node-id=889%3A1159',
    },
  },
};
```

## 参考

[docs(loading): add stories and document for loading component](https://github.com/growingio/gio-design/pull/681)
