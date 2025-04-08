## 🚀 发布汉化版本

1. **运行翻译键值检查：**  
   发布前必须先运行 `翻译键值检查` 的 [GitHub Action](https://github.com/TheWanderingCitizen/SCCL/actions/workflows/translation_check.yml)。

2. **处理错误（如有）：**  
   若该 Action 运行失败，请下载其生成的附件，并根据提示内容在 Paratranz 平台修改相应的翻译错误。
![image](https://github.com/user-attachments/assets/8e766841-7a14-403c-b81c-4d4b766377e0)

文件内容示例：
```
[
    {
        "key": "Foxwell_Mercenary_Intro_desc_001,P",
        "original": "Are you an experienced contractor looking to increase your income with some security work? 
Or maybe you’re new to the field and are looking for some hands-on experience? \\n\\nFoxwell Enforcement are looking for enthusiastic 
new contractors to help with local law enforcement. To see if you’re the right fit for us, we’d like for you to head over to 
<EM4>~mission(Location|Address)<EM4> and support the security forces on site. Local gang members have been giving that spot problems. # 这里的动态键值为 ~mission(Location|Address)
Help the local forces take care of these outlaws to qualify for more contract opportunities with Foxwell.\\n\\nContractors are employed 
on a strictly freelance basis. Foxwell expects contractors to supply their own weapons and armor and does not accept any responsibility 
for any injuries, damages, or deaths accumulated during the contract.\\n\\nGood luck,\\n\\nMarcus Clenn\\nFoxwell Enforcement\\n'Security, 
Your Way'\\n\\nFoxwell Enforcement is a bonded security specialist licensed to operate throughout the UEE. We are always looking for 
new operators to join our family. If you or anyone you know is interested, please reach out to one of our contract representatives.",
        "translation": "你是一名希望通过从事安保工作增加收入，经验丰富的承包商吗？或者你是正打算在该领域寻找一些实践经验的新手？\\n\\n
福克斯韦尔安保正在寻找有热情的新承包商来协助当地执法工作。为了确定你是否适合为我们工作，我们希望你前往<EM4>~mission(Destination|Address)<EM4>，# 但翻译的键值为 ~mission(Destination|Address)，不匹配
为现场的安全部队提供支持。当地帮派成员一直在给该地点制造麻烦。帮助当地部队解决这些不法分子，就有资格获得更多与福克斯韦尔签订合同的机会。\\n\\n承包商
严格按照自由职业的原则聘用。福克斯韦尔希望承包商自带武器和盔甲，并且福克斯韦尔不对承包期间的任何伤亡承担任何责任。\\n\\n祝你好运，\\n\\n马库斯·克伦\\n
福克斯韦尔安保\\n“你的方式，你的安全”\\n\\n福克斯韦尔安保是一家获得UEE全境执业许可的担保安全专家公司。我们一直在寻找新的干员加入我们的团队。如果您或您
认识的人有兴趣，请联系我们的合同代表。",
        "original_mismatches": [
            [
                "mission",
                "Location|Address"
            ]
        ],
        "translation_mismatches": [
            [
                "mission",
                "Destination|Address"
            ]
        ],
        "number_mismatches": {},
        "percentage_mismatches": {}
    }
]
```

3. **重新运行检查流程：**  
   修改完毕后，请**再次执行**该检查 Action，直到流程运行成功。

4. **生成汉化包：**  
   成功通过检查后，即可点击对应的发布任务（例如 `java版live/ptu发布`），进行最终发布流程。

![image](https://github.com/user-attachments/assets/436ebfeb-794b-430b-a678-3916e9ca8f0b)

文件生成成功后，中文百科的[本地化页面](https://citizenwiki.cn/Localization)所指向的下载通道会自动更新最新文件。

5. **（可选）手动获取文件**
在 action 成功运行后，会生成 `ini-files` 压缩文件。根据使用需求来发布不同版本的汉化文件即可。

![image](https://github.com/user-attachments/assets/18654ed3-330b-41cb-af3c-a99215167880)


---

## ❗ 注意事项

- 所有 JSON 文件 **必须保留 `.json` 后缀**，否则将无法被识别。
- 请严格按照版本号进行文件命名，以便于后续追踪与版本控制。
- 修改 Paratranz 平台翻译内容后，**务必重新运行检查流程**，确保所有键值合法。

---

如有问题，请提交 Issue 或联系项目维护者。