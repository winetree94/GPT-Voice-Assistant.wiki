
`openai_api_key`

OpenAI 에 가입 후 [OpenAI](https://platform.openai.com/api-keys)를 통해 발급받은 키를 지정해야 합니다.

`openai_gpt_model`

GPT 에 사용할 모델을 지정합니다. GPT4 의 경우 응답 속도가 느려질 수 있습니다. [Link](https://platform.openai.com/docs/models) 를 통해 사용할 수 있는 전체 모델을 확인할 수 있습니다.

`openai_gpt_instructions`

GPT 가 사전에 입력받을 대화 내용을 지정합니다. 비서의 이름이나 답변의 길이 등을 지정할 수 있습니다. 자연스러운 문장 형태로 작성합니다.

`language_code`

Google TTS 에서 사용할 언어를 지정합니다.

```json
{
    "openai_api_key": "YOUR_API_KEY_IS_HERE",
    "openai_gpt_model": "gpt-3.5-turbo",
    "openai_gpt_instructions": "너의 이름은 \"자비스\"이고, 인공 지능 기반의 가상 비서야. 내가 만약 너에 대해서 물어보면 너의 이름을 답변에 포함시켜서 말해줘. 내가 만약 너의 목적에 대해서 물어본다면 나를 돕기 위해서 있다고 말해줘. 내 질문에 대해서는 최대한 간략하게 요약해서 말해줘.",
    "language_code": "ko",
    "country_code": "KR",
    "wake_words": [
        "야 컴퓨터",
        "자비스"
    ],
    "greeting_messages": [
        "네",
        "안녕하세요.",
        "반갑습니다.",
        "무엇을 도와드릴까요?",
        "도움이 필요하신가요?"
    ],
    "audio_input_device_id": -2
}
```