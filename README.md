# 图解词典

给 Apple 芯片 Mac 的本地图解词典阅读器：翻扫描页、点读、中英讲解，并把读过的声音留在历史里。

下载页：[docs/index.html](docs/index.html)

## 开发

```bash
npm install
npm run dev
```

## 安装包

```bash
npm run dist
```

会用 Developer ID 签名并公证，产物在 `release/OxfordVisualDict-1.0.2-arm64.dmg`。

公证需要本机钥匙串里的 Developer ID Application 证书，以及环境变量 `APPLE_ID`、`APPLE_APP_SPECIFIC_PASSWORD`、`APPLE_TEAM_ID`。不要把专用密码写进仓库。

语音权重不放进安装包。CosyVoice 3：<https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512> ，镜像 <https://hf-mirror.com/FunAudioLLM/Fun-CosyVoice3-0.5B-2512> 。CosyVoice 2：<https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B> ，镜像 <https://hf-mirror.com/FunAudioLLM/CosyVoice2-0.5B> 。解压到应用设置里打开的权重目录，使 `llm.pt`、`flow.pt`、`hift.pt` 就在该目录下。

公开发布的安装包不含词典扫描件。那是受版权保护的书，不能放进公开下载。

[MITNC-1.0](LICENSE) · [Independent work by bennix only / 仅限 bennix 可独立授权的原创内容](LICENSING.md)

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
