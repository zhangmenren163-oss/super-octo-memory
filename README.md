# super-octo-memory
第二个库
$code = @"
import os
from openai import OpenAI

client = OpenAI(
    api_key="你的DEEPSEEK_API_KEY",
    base_url="https://api.deepseek.com"
)

messages = [
    {
        "role": "system", 
        "content": "你是一个精通 Windows 批处理（.bat）和自动化配置的脚本专家。请用最精简、稳健的代码回答用户。"
    }
]

print("🤖 DeepSeek 专属小助手已上线！(输入 'exit' 退出)")

while True:
    user_input = input("\n👤 你：")
    if user_input.lower() == 'exit':
        break
        
    messages.append({"role": "user", "content": user_input})
    
    try:
        response = client.chat.completions.create(
            model="deepseek-chat",
            messages=messages,
            temperature=0.3,
            stream=False
        )
        
        reply = response.choices[0].message.content
        print(f"\n🤖 助手：\n{reply}")
        messages.append({"role": "assistant", "content": reply})
        
    except Exception as e:
        print(f"❌ 错误: {e}")
"@

$code | Out-File -FilePath "C:\Users\$env:USERNAME\Desktop\deepseek_assistant.py" -Encoding UTF8
