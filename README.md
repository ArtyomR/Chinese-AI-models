# Chinese AI models
List of Chinese AI models
This list is based on information from Telegram channel [Китайский Искусственный Интеллект | 中国人工智能](https://t.me/chinese_ai_news) and VK group [Китайский Искусственный Интеллект | 中国人工智能](https://vk.ru/club236667139)

## LLMs

| LLM Name       | Release   | Developer     | Description                                                                 | Lang      | Links                                                                                                                                                                                                 |
| :------------- | :-------- | :------------ | :-------------------------------------------------------------------------- | :-------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Qwen 2.5-Max| 29.01.25 |[Alibaba Cloud](https://eu.alibabacloud.com/en)  | This model is the latest version of Qwen, featuring enhanced multimodal capabilities and improved performance for both image and text understanding tasks. It supports a wide range of applications including chatbots, content generation, and more. |RU, EN, CN| [Homepage](https://tongyi.aliyun.com/)<br>[HuggingFace](https://huggingface.co/collections/Qwen/qwen25) <br> [GitHub](https://github.com/QwenLM/Qwen2.5) <br>[Paper](https://arxiv.org/abs/2412.15115)<br>[Chat With](https://chat.qwenlm.ai/) <br>[News](https://t.me/chinese_ai_news/3978)|
| DeepSeek-R1| 20.01.25  | [Deepseek](https://www.deepseek.com/) | We introduce our first-generation reasoning models, DeepSeek-R1-Zero and DeepSeek-R1. | RU, EN, CN | [Homepage](https://www.deepseek.com/)<br>[HuggingFace](https://huggingface.co/deepseek-ai/deepseek-r1-678e1e131c0169c0bc89728d)<br>[GitHub](https://github.com/deepseek-ai)<br>[Paper](https://github.com/deepseek-ai/DeepSeek-R1/blob/main/DeepSeek_R1.pdf)<br>[Chat With](https://chat.deepseek.com/) <br>[News](https://t.me/chinese_ai_news/3898) |
| Qwen1.5        | 06.02.24  | [Alibaba Cloud](https://eu.alibabacloud.com/en) | Qwen1.5 is the improved version of Qwen, the large language model series.                                                                 |           | [Homepage](https://tongyi.aliyun.com/)<br>[HuggingFace](https://huggingface.co/collections/Qwen/qwen15-65c0a2f577b1ecb76d786524)<br>[GitHub](https://github.com/QwenLM/Qwen1.5)                       |
| Tiangong 2.0 MoE | 06.02.24 | [Kunlun Wanwei](https://home.tiangong.cn/) | It adopts the industry's top MoE expert hybrid model architecture and has stronger ability to handle complex tasks. Supports ultra-long context windows of up to 100K. *Probably some specific access is required for non China users.* | CN        | [Homepage](https://home.tiangong.cn/)<br>[News](https://t.me/chinese_ai_news/1868)                                                                                                                   |
| deepseek-moe, -coder, -llm, etc | 01.12.23 | [Deepseek](https://www.deepseek.com/) | It has been trained from scratch on a vast dataset of 2 trillion tokens in both English and Chinese.                                      | RU, CN, EN | [HuggingFace](https://huggingface.co/deepseek-ai)<br>[GitHub](https://github.com/deepseek-ai)<br>[arXiv](https://arxiv.org/pdf/2401.14196.pdf)<br>[Chat With](https://chat.deepseek.com/)             |
| iFlytekSpark-13B-base, -chat, -Lora, -Character | 30.01.24 | [iFLYTEK](https://www.iflytek.com/en/) | According to the tests by iFlytek, it is 20%+ ahead of other open source models of the same size in many aspects.                         |           | [Gitee](https://gitee.com/iflytekopensource/iFlytekSpark-13B)<br>[News](https://t.me/chinese_ai_news/1822)                                                                                           |
| MiniCPM-2B     | 01.02.24  | [OpenBMB](https://www.openbmb.cn/home) | An end-side LLM outperforms Llama2-13B.                                                                                                   |           | [HuggingFace](https://huggingface.co/openbmb)<br>[GitHub](https://github.com/OpenBMB/MiniCPM)<br>[News](https://t.me/chinese_ai_news/1843)                                                           |

## Multimodal Models
| Nodel Name  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| Qwen-VL-Max |06.02.24 |[Alibaba Cloud](https://eu.alibabacloud.com/en)  | This WebUI is based on Qwen-VL-Max, the upgraded version of Qwen-VL |CN| [Homepage](https://tongyi.aliyun.com/)<br>[HuggingFace](https://huggingface.co/spaces/Qwen/Qwen-VL-Max) <br> [GitHub](https://github.com/QwenLM/Qwen-VL#qwen-vl-plus)|
| Tiangong 2.0 MoE |06.02.24 |[Kunlun Wanwei](https://home.tiangong.cn/)   | Supports multi-modal applications such as graphic and text dialogues, and text and text graphics, and supports ultra-long context windows of up to 100K. *Probably some specific access is required for non China users.*|CN| [Homepage](https://home.tiangong.cn/)<br>[News](https://t.me/chinese_ai_news/1868)|
| MiniCPM-V (i.e., OmniLMM-3B)| 01.02.24 | [OpenBMB](https://www.openbmb.cn/home) | It is an efficient version with promising performance for deployment. The model is built based on MiniCPM-2B and SigLip-400M, connected by a perceiver resampler. | CN EN | [HuggingFace](https://huggingface.co/openbmb/MiniCPM-V) <br> [GitHub](https://github.com/OpenBMB/OmniLMM) <br>[Demo](http://120.92.209.146/)|

## Text-to-Image
| Model Name  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| PixWeaver | 30.04.24 | [Shengshu Technology](https://www.shengshu-ai.com/home) | Image generation. | CN | [HomePage](https://pw.shengshu-ai.com/)|
| SDXL-Lightning | 22.02.24 | [BiteDance](https://www.bytedance.com/) | SDXL-Lightning is a lightning-fast text-to-image generation model. It can generate high-quality 1024px images in a few steps. | RU CN EN | [arXiv](https://arxiv.org/abs/2402.13929)<br>[HuggingFace](https://huggingface.co/ByteDance/SDXL-Lightning)<br>[Demo](https://huggingface.co/spaces/AP123/SDXL-Lightning)<br>[News](https://t.me/chinese_ai_news/1970)|

## Text-to-Video
| Model Name  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| Vidu | 29.04.24 | [Shengshu Technology](https://www.shengshu-ai.com/home) | The firm has released several demo clips produced by Vidu, which can generate 1080p videos as long as 16 seconds | CN | [HomePage](https://www.shengshu-ai.com/home)<br>[News](https://t.me/chinese_ai_news/1970)|

## Audio2Video
| Model Name  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| EMO | 27.02.24 | [Alibaba](https://www.alibabacloud.com/solutions/ai/data-intelligence) | EMO, an expressive audio-driven portrait-video generation framework. Input a single reference image and the vocal audio, we can generate videos with any duration depending on the length of input video. | RU? CN EN | [arXiv](https://arxiv.org/pdf/2402.17485.pdf)<br>[GitHub](https://humanaigc.github.io/emote-portrait-alive/)<br>[News](https://t.me/c/1964713155/2495)|

## AI platforms
| Platform Name  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| Coze | 01.02.24 | [BiteDance](https://www.bytedance.com/) | Coze is a next-generation AI Bot development platform. Regardless of your programming experience, Coze enables you to effortlessly create various chatbots and deploy them across different social platforms and messaging apps like Discord, Telegram, LINE & Slack! | CN EN | [Coze.com](https://www.coze.com/)<br>[Coze.cn](https://www.coze.cn/)<br>[News](https://t.me/chinese_ai_news/1860)|

## Voice Assistants
| Voice Assistant | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| Celia / Xiaoyi / AI Voice | 2019 | [Huawei](https://consumer.huawei.com/en/) | Celia answers your questions and helps you get things done hands-free, so you can focus on the more important things in life. | CN EN RU? +4 | [Homepage](https://consumer.huawei.com/en/emui/celia/)<br>[Support](https://consumer.huawei.com/en/support/content/en-us15914950/)<br>[News](https://t.me/chinese_ai_news/1958)|

## Leaderboards
| Leaderboard  | Release | Developer     | Description                      | Lang | Links |
| :-------- | :---- |:-------      | :-------------------------------- |:---- | :-------------- |
| CompassRank | | [OpenCompass](https://opencompass.org.cn/home) | It is a platform focused on evaluation of AGI, include Large Language Model and Multi-modality Model. | CN EN | [HuggingFace](https://huggingface.co/opencompass)<br>[GitHub](https://github.com/open-compass/opencompass)<br>[News](https://t.me/chinese_ai_news/1886)|

You can find Chinese AI news on ["Китайский Искусcтвенный Интеллект | 中国人工智能"](https://t.me/chinese_ai_news).
