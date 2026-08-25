# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。需要精确外形时，把 `../assets/black-whale-reference.png` 作为图像参考输入，并用 `../assets/black-whale.svg` 核对轮廓。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean absurd product-sketch feeling. No gradients, shadows, paper texture, complex background, commercial vector style, PPT infographic look, cute mascot poster, children's illustration, or realistic UI.

Recurring IP character required:
黑色小鲸鱼, matching the supplied canonical reference: a black whale with a rounded arched body, a clearly raised forked tail fluke, one short lower pectoral fin, a large white underbelly negative space, a smaller white cheek/gill negative space, and one restrained white dot eye. Render the whale first as exactly one uninterrupted black silhouette. The head, body, tail stalk, and forked tail fluke must form one physically connected component. No paper, pipe, rope, arrow, machine, label, or white channel may cut through or replace the body-to-tail connection. Attach tools outside the silhouette at the mouth, fin, tail tip, or water spout. Do not create a detached tail, a second partial whale, or an isolated black body fragment. Preserve the calm blank expression; no legs, clothing, blush, eyelashes, oversized eyes, or cute smile. 黑色小鲸鱼 must perform the core conceptual action, not decorate the scene.

Theme:
{正文配图主题}

Structure type:
{Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{先描述完整连续的鲸鱼轮廓，再说明嘴、胸鳍、尾鳍末端或喷水如何从轮廓外连接主要物件，以及信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art and 黑色小鲸鱼. Orange for the main flow, path, or arrows. Red only for key warnings, problems, or results. Blue only for secondary notes, feedback, or system state.

Constraints:
One image explains only one core structure. Default to exactly one complete whale. Before adding props, verify that the whale reads as one continuous silhouette from head through body and tail stalk to the forked tail fluke. Keep every prop outside the body-to-tail junction. Keep the main subject around 40%-60% of the canvas and preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner or write the structure type on the image. Do not make a formal diagram, course slide, dense explainer, ocean-themed mascot scene, or children's illustration. Do not copy prior examples; invent a fresh visual metaphor for this article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background. Preserve everything else exactly: character, labels, paths, line style, composition, aspect ratio, and image quality. Do not add new text or objects.
```

增强角色参与感：

```text
Regenerate this illustration with the same core meaning and simple layout. Make 黑色小鲸鱼 indispensable to the conceptual action: its body, tail, fins, mouth, or water spout should physically drive the structure. Match the supplied canonical SVG silhouette. Do not leave it floating beside the diagram. Keep the scene clean, sparse, hand-drawn, deadpan, and not cute.
```

修复鲸身与尾鳍断裂：

```text
Edit the provided illustration using the supplied canonical whale reference. Change only the black whale anatomy. Render exactly one complete whale: the rounded body, tail stalk, and raised forked tail fluke must form one uninterrupted connected black silhouette. Remove every detached tail, second partial whale, and isolated black body fragment. Move papers, pipes, ropes, arrows, machines, and labels outside the body-to-tail junction; connect them externally at the mouth, fin, tail tip, or water spout. Preserve the existing composition, mechanism, labels, colors, white background, line style, aspect ratio, and image quality. Do not add new text or objects.
```
