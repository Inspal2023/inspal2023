# Magic Brush AI - 应用开发与迁移指南

---

## 1. 项目概述

### 1.1 核心目标
本项目旨在打造一款创新的移动端H5应用，让用户通过摄像头捕捉的空中手势进行绘画，并利用Google Gemini的生成式AI模型将手绘线稿转化为风格独特的艺术作品。

### 1.2 目标用户
*   **用户画像**: 创意爱好者、科技尝鲜者、寻求新奇AI互动体验的年轻用户。
*   **使用场景**:
    *   **休闲创作**: 在闲暇时间进行有趣的空中涂鸦。
    *   **社交分享**: 生成独特的AI艺术作品并分享到社交媒体。
    *   **技术探索**: 体验前沿的手势识别与多模态AI图像生成技术。

### 1.3 技术栈
本项目当前为纯前端单页应用 (SPA)，不包含后端和数据库。

| 类别             | 技术/模型                  | 版本/说明                                      |
| :--------------- | :------------------------- | :----------------------------------------------- |
| **前端框架**     | React, TypeScript          | `^19.2.0` (via import map)                      |
| **状态管理**     | React Context API          | 内置于React，用于轻量级全局状态管理。          |
| **计算机视觉**   | MediaPipe HandLandmarker   | `@latest`, 用于高性能的浏览器内手部追踪。        |
| **样式与UI**     | Tailwind CSS, Google Fonts | 用于快速构建现代化UI。                           |
| **浏览器技术**   | Canvas API, WebRTC, `requestAnimationFrame` | 实现绘画、摄像头访问和高效渲染。               |
| **模块加载**     | ES Modules & Import Maps   | 现代化的浏览器原生模块加载方案，无需打包。       |
| **第三方AI服务** | Google Gemini API          | `@google/genai@^1.28.0`                          |
|                  | - `gemini-2.5-pro`         | 用于视觉分析和文本翻译。                         |
|                  | - `gemini-2.5-flash-image` | 核心图像生成模型。                             |
|                  | DeepSeek API               | 通过 `fetch` 调用                                |
|                  | - `deepseek-chat`          | 用于高质量的中文提示词创作与优化。             |

---

## 2. 功能设计详述

### 2.1 功能模块清单

| 一级模块     | 二级模块                 | 描述                                                               |
| :----------- | :----------------------- | :----------------------------------------------------------------- |
| **欢迎页**   | 权限请求                 | 引导用户授权摄像头访问权限。                                       |
| **绘画页**   | 摄像头画面预览           | 实时显示摄像头捕捉的画面。                                         |
|              | 手势绘画 (Gesture Mode)  | 通过检测“捏合”手势进行空中绘画。                                   |
|              | 触屏绘画 (Touch Mode)    | 提供传统的触屏/鼠标绘画作为备用方案。                              |
|              | 绘画工具栏               | 包括完成、颜色选择、模式切换、翻转摄像头、清空画布等功能。         |
| **配置页**   | 线稿预览                 | 展示用户在绘画页完成的线稿。                                       |
|              | 风格选择                 | 提供预设的艺术风格供用户选择。                                     |
|              | 提示词输入               | 用户输入文本提示词来描述期望的画面内容。                           |
|              | AI辅助创作               | “获取灵感”：基于线稿生成提示词；“优化”：润色现有提示词。           |
|              | 生成模式选择             | “AI猜猜”：AI自由发挥；“开始绘制”：根据用户输入精确生成。          |
| **预览页**   | 生成结果展示             | 显示AI生成的最终艺术作品。                                         |
|              | 作品信息                 | 展示所用风格、渲染耗时等信息。                                     |
|              | 操作功能                 | 提供“重新渲染”和“下载图片”的功能。                               |
| **通用模块** | 全局加载动画 (Loading)   | 在AI处理期间提供视觉反馈，并显示趣味文案。                         |
|              | 全局错误提示 (Toast)     | 在发生错误时（如权限拒绝、API失败）向用户显示简短提示。            |

### 2.2 核心业务流程图

#### 主流程：从绘画到作品生成
这是一个简化的用户旅程活动图描述。

```
(开始) --> [用户打开应用] --> [显示欢迎页]
   |
   V
[用户授权摄像头] --> [进入绘画页] --> [用户通过手势/触屏绘画]
   |
   V
[用户点击"完成"] --> [进入配置页] --> [用户选择风格/输入提示词]
   |
   V
[用户点击"开始绘制"] --> [显示加载动画] --> [前端调用AI服务]
   |
   V
[AI服务返回图片] --> [进入预览页] --> [显示最终作品]
   |
   V
[用户下载/重新生成/返回] --> (结束)
```

**交互步骤详解 (`开始绘制` 流程):**
1.  **用户 (User)** 在 **配置页 (Frontend)** 输入提示词 `prompt` 和风格 `style`，点击“开始绘制”。
2.  **前端 (Frontend)** 触发 `runDrawingAssistantAgent` 函数。
3.  **前端** 调用 **Gemini API** (`gemini-2.5-pro`) 将中文 `prompt` 和 `style` 翻译为英文。
4.  **前端** 构造一个包含严格指令的结构化英文提示词。
5.  **前端** 将用户的线稿 `lineArt` 和结构化提示词一同发送给 **Gemini API** (`gemini-2.5-flash-image`)。
6.  **Gemini API** 返回生成的图片数据。
7.  **前端 (Frontend)** 接收图片数据，切换到 **预览页 (Frontend)** 并展示给用户。

### 2.3 UI/UX设计

*   **欢迎页 (`WelcomeScreen.tsx`)**: 采用活泼的黄色渐变背景和涂鸦水印，营造轻松艺术氛围。通过毛玻璃效果的卡片突出核心信息，引导用户授权。
*   **绘画页 (`DrawingScreen.tsx`)**: 沉浸式设计，摄像头画面作为背景。底部工具栏采用圆润的、带有渐变和玻璃质感的按钮，图标清晰，交互反馈（如点击缩放）明确。三层Canvas设计确保了实时反馈（指尖光点）与最终画作的分离，体验流畅。
*   **配置页 (`ConfigScreen.tsx`)**: 布局清晰，上方为线稿预览，中间为风格选择器，下方为提示词输入框。风格选择器使用图标和颜色区分，选中状态有放大的视觉强调。底部固定两个主要的行动号召按钮（CTA），“AI猜猜”和“开始绘制”，并通过`disabled`状态清晰传达了可交互性。
*   **预览页 (`PreviewScreen.tsx`)**: 视觉焦点是生成的作品本身，采用3:4的竖屏卡片展示。作品信息简洁明了。底部操作按钮功能明确。整体色调与欢迎页呼应，保持了应用的一致性。

---

## 3. 技术实现细节

### 3.1 系统架构图
本应用为纯客户端架构，所有逻辑均在用户浏览器中执行。其内部分层如下：

```
+-------------------------------------------------------------+
|                     用户 (User)                             |
+-------------------------------------------------------------+
       ^                       |
       | User Interaction      | UI Events
       v                       v
+-------------------------------------------------------------+
| UI/视图层 (View Layer) - React Components                   |
| WelcomeScreen | DrawingScreen | ConfigScreen | PreviewScreen|
| (JSX, Tailwind CSS)                                         |
+-------------------------------------------------------------+
       ^                       |
       | State Updates         | Read State
       v                       v
+-------------------------------------------------------------+
| 状态管理层 (State Management) - React Context API           |
| (AppState: screen, lineArt, prompt, generatedImage, etc.)   |
+-------------------------------------------------------------+
       |                       |                       ^
       | AI Task Trigger       | Vision Task Trigger   | AI/Vision Results
       v                       v                       |
+----------------------+--------------------------------------+
|   AI服务层 (AI Service)  |    计算机视觉层 (Computer Vision)    |
|   geminiService.ts   |    DrawingScreen.tsx (MediaPipe)     |
+----------------------+--------------------------------------+
       |                       |
       | HTTP Requests         | Camera Stream Processing
       v                       v
+----------------------+--------------------------------------+
| 外部服务 (External)  |  浏览器API (Browser APIs)            |
| Google Gemini API    |  WebRTC (getUserMedia)               |
| DeepSeek API         |  Canvas API                          |
+----------------------+--------------------------------------+
```
**数据流**:
1.  用户通过**UI层**与应用交互。
2.  交互事件触发**状态管理层**的数据更新。
3.  UI层根据状态变化重新渲染。
4.  特定操作（如绘画、生成图片）会调用**AI服务层**或**计算机视觉层**。
5.  这些服务层与**外部服务**或**浏览器API**通信，并将结果返回更新到**状态管理层**。

### 3.2 数据库设计
本项目为纯前端应用，**无数据库**。所有状态都是临时的，存储在React的内存状态中，页面刷新后会丢失。

### 3.3 API接口文档
应用通过 `geminiService.ts` 模块与外部AI服务交互。以下是核心函数的接口定义摘要：

#### `runDrawingAssistantAgent(lineArt, prompt, style)`
*   **描述**: 绘画助手代理。精确控制生成，使用线稿作为结构，结合提示词和风格。
*   **参数**:
    *   `lineArt: string` (required): Base64格式的用户线稿图片数据。
    *   `prompt: string` (required): 用户的中文文本提示词。
    *   `style: string` (required): 用户选择的中文风格名称。
*   **返回**: `Promise<string>` - Base64格式的生成图片数据。
*   **内部调用**: `translateToEnglish`, `generateImageFromApi`.

#### `runAiGuessAgent(lineArt)`
*   **描述**: AI猜画代理。AI根据线稿自由发挥创意进行生成。
*   **参数**:
    *   `lineArt: string` (required): Base64格式的用户线稿图片数据。
*   **返回**: `Promise<string>` - Base64格式的生成图片数据。
*   **内部调用**: `gemini-2.5-pro` (视觉分析), `deepseek-chat` (创意写作), `translateToEnglish`, `generateImageFromApi`.

---

## 4. 部署与运维手册

### 4.1 环境配置
*   **运行环境**: 任何支持现代Web标准的桌面或移动端浏览器 (推荐最新版 Chrome, Safari, Edge)。
*   **软件依赖**: 无需安装，所有依赖通过CDN (`aistudiocdn.com`, `jsdelivr.net`) 加载。
*   **网络要求**: 需要能够访问 `googleapis.com` (Gemini API) 和 `deepseek.com` (DeepSeek API)。

### 4.2 部署流程
1.  **获取代码**: 将项目所有文件（`index.html`, `index.tsx`, `App.tsx`等）放置在服务器的同一目录下。
2.  **配置环境变量**: 确保部署环境（如服务器、容器、Vercel/Netlify等平台）中设置了名为 `API_KEY` 的环境变量，其值为您的有效Google Gemini API密钥。应用会通过 `process.env.API_KEY` 读取此密钥。
3.  **启动HTTP服务**: 使用任何静态文件服务器托管项目文件。例如，使用 `serve` 包：
    ```bash
    # 安装 serve (如果尚未安装)
    npm install -g serve

    # 在项目根目录启动服务
    serve .
    ```
4.  **访问应用**: 在浏览器中打开服务器提供的地址 (如 `http://localhost:3000`)。

### 4.3 配置文件说明
本项目没有传统的配置文件。唯一的外部配置是 **Google Gemini API密钥**。

*   **变量名**: `API_KEY`
*   **配置方式**: 必须通过**环境变量**注入到应用的运行环境中。**请勿**将密钥硬编码到任何前端代码中。
*   **`DeepSeek API Key`**: 当前在 `geminiService.ts` 中为演示目的硬编码。在生产环境中，应将其移除，并通过安全的方式（如通过后端代理）提供。

---

## 5. 项目克隆与迁移指南

### 5.1 环境初始化清单
在新服务器上部署本项目的步骤：

1.  [ ] **复制代码**: 将项目所有文件克隆或复制到服务器的目标目录。
2.  [ ] **安装静态服务器 (可选)**: 如果服务器上没有HTTP服务，安装一个。
3.  [ ] **设置环境变量**: 配置 `API_KEY` 环境变量。
4.  [ ] **启动服务**: 启动HTTP服务器。
5.  [ ] **防火墙/网络配置**: 确保服务器的HTTP端口 (如 `3000`) 已对外开放，并且服务器可以访问外部API。

### 5.2 数据迁移方案
本项目是纯客户端应用，**不存储任何用户数据**，因此无需进行数据迁移。

### 5.3 启动与验证
1.  **启动指令**:
    ```bash
    # 确保 API_KEY 已设置
    serve . -l 3000 # 在 3000 端口启动
    ```
2.  **冒烟测试用例**:
    *   **用例1: 应用加载与授权**: 在浏览器中打开应用URL。预期看到欢迎页面，点击“授权摄像头”后，浏览器弹出权限请求。
    *   **用例2: 绘画功能**: 授权后进入绘画页。尝试使用触屏或鼠标绘画。切换到手势模式，在摄像头前做捏合手势并移动。预期屏幕上能成功绘制出线条。
    *   **用例3: AI辅助功能**: 完成一幅画作，进入配置页。不输入提示词，点击“灵感”按钮（✨）。预期提示词输入框被自动填充了相关内容。
    *   **用例4: 核心生成流程**: 在配置页输入提示词 "一只猫"，选择任一风格，点击“开始绘制”。预期看到加载动画，随后跳转到预览页并显示一张风格化的猫的图片。
    *   **用例5: 下载功能**: 在预览页，点击“下载图片”按钮。预期浏览器开始下载生成的图片文件。

---

## 6. [技术方案] 迁移至 MiniMax & Supabase 平台

本部分为前瞻性技术方案，旨在指导将当前项目架构迁移至以 MiniMax Agent 为核心、Supabase 为后端的服务化架构。

### 第一部分：API网关迁移与重构

将对`gemini-2.5-flash-image`的直接调用，切换为通过统一的“多米API平台”`nano-banana`接口。

**1. 认证与请求流程**
*   **认证机制**: 采用 `Bearer Token` 认证。所有API请求必须在HTTP Header中包含 `Authorization` 字段。
*   **Header设置**: `Authorization: Bearer YOUR_DOMI_API_KEY`

**2. 请求/响应结构**
*   **Endpoint**: `https://api.domi.ai/v1/images/generations`
*   **方法**: `POST`
*   **请求体 (Request Body)**:
    ```json
    {
      "model": "nano-banana",
      "prompt": "A detailed English description of the desired image.",
      "image_base64": "data:image/png;base64,iVBORw0KGgo...",
      "n": 1,
      "size": "1024x1024"
    }
    ```
    *   `model` (string, required): 要使用的模型标识符。
    *   `prompt` (string, required): 图像生成的英文提示词。
    *   `image_base64` (string, optional): 作为参考图的Base64编码线稿。
    *   `n` (integer, optional): 生成图像的数量，默认为1。
    *   `size` (string, optional): 生成图像的尺寸，默认为`1024x1024`。

*   **响应体 (Response Body)**:
    ```json
    {
      "created": 1677649963,
      "data": [
        {
          "image_base64": "data:image/png;base64,R0lGODlhAQABAIAAAAAAAP..."
        }
      ]
    }
    ```

**3. 代码实现 (Node.js 示例)**
此函数封装了对`nano-banana`接口的调用。

```javascript
async function generateImageWithDomi(prompt, lineArtBase64, apiKey) {
  const endpoint = 'https://api.domi.ai/v1/images/generations';
  const headers = {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${apiKey}`
  };

  const body = {
    model: 'nano-banana',
    prompt: prompt,
    n: 1,
    size: '1024x1024'
  };

  if (lineArtBase64) {
    body.image_base64 = lineArtBase64;
  }

  try {
    const response = await fetch(endpoint, {
      method: 'POST',
      headers: headers,
      body: JSON.stringify(body)
    });

    if (!response.ok) {
      const errorBody = await response.json();
      throw new Error(`API Error (${response.status}): ${errorBody.error.message}`);
    }

    const data = await response.json();
    return data.data[0].image_base64;
  } catch (error) {
    console.error('Failed to call Domi API:', error);
    throw error;
  }
}
```

**4. 配置管理**
*   **最佳实践**: 严禁将API密钥硬编码在前端代码中。应使用环境变量进行管理。
*   **环境变量**:
    *   `DOMI_API_ENDPOINT`: `https://api.domi.ai/v1/images/generations`
    *   `DOMI_API_KEY`: `your_secret_api_key_here`
*   在后端服务（如Supabase Edge Function）中，通过 `Deno.env.get("DOMI_API_KEY")` 的方式安全读取。

### 第二部分：后端服务迁移至Supabase

使用Supabase作为BaaS (Backend as a Service)，托管API调用逻辑、管理密钥和记录日志。

**1. 功能识别与重构**
*   **API密钥管理**: 将`DOMI_API_KEY`从项目代码中移除，存放在Supabase的Secrets Manager中。**理由**: 提高安全性，避免密钥在客户端暴露。
*   **API代理**: 创建一个Supabase Edge Function作为前端和多米API之间的安全代理。**理由**: 隐藏真实的API端点和认证信息，便于未来统一管理、限流或计费。
*   **调用日志记录**: 每一次成功的图像生成都在Supabase数据库中创建一条日志。**理由**: 用于数据分析、用户行为追踪、成本监控和问题排查。
*   **内容存储 (未来扩展)**: 用户生成的图片可以保存到Supabase Storage中，并与用户账户关联。**理由**: 实现用户作品画廊、历史记录等持久化功能。

**2. 数据模型设计 (SQL DDL)**
```sql
-- 记录每一次AI图像生成的日志
CREATE TABLE generation_logs (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  user_id UUID REFERENCES auth.users(id), -- 关联到Supabase认证用户
  prompt TEXT NOT NULL,
  style_used VARCHAR(100),
  render_time_ms INT,
  generated_image_url TEXT, -- 指向Supabase Storage中的图片URL
  created_at TIMESTAMPTZ DEFAULT NOW() NOT NULL
);

-- 为 generation_logs 表启用行级安全
ALTER TABLE generation_logs ENABLE ROW LEVEL SECURITY;
```

**3. 后端逻辑实现 (Supabase Edge Function)**
创建一个名为 `image-generator` 的Edge Function。

`supabase/functions/image-generator/index.ts`:
```typescript
import { serve } from 'https://deno.land/std@0.168.0/http/server.ts'
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

// 处理CORS预检请求
const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const { prompt, lineArt, style } = await req.json()
    
    // 从环境变量中安全地获取多米API密钥
    const domiApiKey = Deno.env.get('DOMI_API_KEY');
    if (!domiApiKey) throw new Error('DOMI_API_KEY is not set in Supabase secrets.');
    
    // --- 1. 调用外部AI API ---
    const domiResponse = await fetch('https://api.domi.ai/v1/images/generations', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${domiApiKey}`
      },
      body: JSON.stringify({
        model: 'nano-banana',
        prompt: await translateToEnglish(prompt), // 假设有翻译函数
        image_base64: lineArt
      })
    });

    if (!domiResponse.ok) throw new Error('Failed to generate image from Domi API.');
    
    const domiData = await domiResponse.json();
    const generatedImageBase64 = domiData.data[0].image_base64;

    // --- 2. (可选) 记录日志到Supabase数据库 ---
    const supabaseAdminClient = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
    );
    
    // 注意: 实际应用中可能需要先将base64上传到storage再记录URL
    await supabaseAdminClient.from('generation_logs').insert({
      prompt: prompt,
      style_used: style,
      // user_id, render_time_ms 等字段需要从请求或计算中获取
    });

    // --- 3. 返回结果给前端 ---
    return new Response(JSON.stringify({ image: generatedImageBase64 }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      status: 200,
    })

  } catch (error) {
    return new Response(JSON.stringify({ error: error.message }), {
      headers: { ...corsHeaders, 'Content-Type': 'application/json' },
      status: 500,
    })
  }
})

// 简化的翻译函数示例
async function translateToEnglish(text: string): Promise<string> {
  // 在Edge Function中，可以调用Gemini或其他翻译服务
  // 此处为伪代码
  return `${text} (translated)`;
}
```

**4. 安全与权限**
*   **函数调用安全**: 在Supabase仪表盘中为 `image-generator` 函数启用JWT验证，确保只有登录用户才能调用。
*   **行级安全 (RLS)**: 为 `generation_logs` 表设置RLS策略，确保用户只能查看自己的生成记录。
    ```sql
    -- 用户只能查看自己的日志
    CREATE POLICY "Users can view their own logs"
    ON generation_logs FOR SELECT
    USING (auth.uid() = user_id);

    -- 用户只能为自己创建日志
    CREATE POLICY "Users can create their own logs"
    ON generation_logs FOR INSERT
    WITH CHECK (auth.uid() = user_id);
    ```

### 第三部分：手势识别功能迁移与优化

**1. 迁移可行性分析**
*   **当前实现**: 本项目采用MediaPipe HandLandmarker在**客户端（浏览器）**进行实时手势识别。视频流数据完全在本地处理，不经过网络传输。
*   **迁移至MiniMax Agent (服务器端)**: 将此功能迁移至服务器端意味着需要将用户的摄像头视频流实时传输到服务器，由服务器进行手势识别，再将结果返回给客户端。
*   **结论**: **强烈不推荐直接迁移。**
*   **原因**:
    1.  **网络延迟 (Latency)**: 视频流的上传、服务器处理、结果下传会引入数百毫秒甚至秒级的延迟，完全无法满足“实时绘画”的流畅性要求。用户的指尖移动和屏幕上的线条绘制会有明显的滞后。
    2.  **带宽成本 (Bandwidth Cost)**: 持续上传视频流会消耗大量用户和服务器的带宽资源，成本高昂且对用户网络环境要求苛刻。
    3.  **计算资源浪费**: 客户端设备（尤其是现代智能手机）的GPU完全有能力处理MediaPipe这类轻量级模型，将其转移到服务器是不必要的资源浪费。
    *   **总结**: 当前的客户端实时处理方案是该应用场景的**最佳实践**。

**2. 技术选型与备选方案**
*   **首选方案**: **维持并优化现有的客户端方案。** MediaPipe是Google专为端侧设备优化的业界领先的CV解决方案，具有高性能和低资源消耗的特点，非常适合本项目。
*   **备选方案**: TensorFlow.js with a hand-detection model (如HandPose)。功能类似，但MediaPipe通常在封装和性能上更有优势。无需更换。
*   **优化流程架构图 (维持客户端)**:
    ```
    +-----------------+     +-----------------+     +--------------------------+
    |  Camera Input   | --> |  Video Element  | --> | requestAnimationFrame Loop |
    | (WebRTC)        |     | (HTML5)         |     | (JavaScript)             |
    +-----------------+     +-----------------+     +--------------------------+
           |
           | (All within the user's browser)
           v
    +--------------------------+     +--------------------------+
    |  Draw to Canvas          | <-- |  Hand Landmark Results   |
    | (Render final line art)  |     | (X, Y Coordinates)       |
    +--------------------------+     +--------------------------+
           ^
           |
    +----------------------------------------+
    |  MediaPipe HandLandmarker Processing   |
    |  (Leverages Browser GPU)               |
    +----------------------------------------+
    ```

**3. 实施策略 (客户端优化)**
无需迁移，而是对现有客户端实现进行加固和优化。

*   **帧率控制与预处理**: 当前代码使用`requestAnimationFrame`，它已经能很好地与浏览器的刷新率同步。为进一步优化，可以在处理前降低输入视频的解析度。
    ```javascript
    // 在 predictWebcam 函数中，可以对送入 detectForVideo 的 video 元素进行调整
    // 例如，创建一个小尺寸的离屏canvas来绘制每一帧，再将这个小canvas作为输入
    // 这可以显著降低低性能设备上的计算负载

    // 伪代码示例
    const offscreenCanvas = new OffscreenCanvas(640, 360);
    const offscreenCtx = offscreenCanvas.getContext('2d');
    
    function predict() {
        offscreenCtx.drawImage(videoRef.current, 0, 0, 640, 360);
        const results = handLandmarker.detectForVideo(offscreenCanvas, Date.now());
        // ... rest of the logic
        requestAnimationFrame(predict);
    }
    ```

*   **使用Web Workers (高级优化)**: 为了确保最流畅的UI体验，可以将整个MediaPipe的推理过程移至一个Web Worker中。
    *   **主线程**: 负责从摄像头捕获视频帧，将帧数据（如ImageData）发送给Worker。
    *   **Worker线程**: 独立于主线程运行。它接收视频帧，运行HandLandmarker模型，并将计算出的关键点坐标结果发送回主线程。
    *   **优势**: 即使手势识别计算出现短暂峰值，也不会冻结或卡顿UI（如按钮点击、动画等），因为所有重计算都在后台线程进行。

*   **在MiniMax Agent中部署**: MiniMax Agent不适合承载这种**实时、流式**的CV任务。它更适合处理**非实时、事件驱动**的CV任务，例如：用户完成绘画后，可以发送**单张**线稿图片给MiniMax Agent，由Agent进行更复杂的分析、分类或描述，而不是处理视频流。
