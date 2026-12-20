# 豪瑞·双层PDF专家：更新接口 v1

清单：https://raw.githubusercontent.com/panchuangao/haorui-pdf-updates/main/update-manifest.json

当前仅提供接口联调，尚无正式版本或组件可以下载安装。客户端只能读取并显示“暂无可用更新”；不能据此卸载本地组件或变更配置。V0.7.2 内测与本接口独立。

## 清单约定

UTF-8 JSON，schema_version=1，channel=stable。latest_stable 为主程序正式语义版本（字符串，未发布时 null）；published_at 为 UTC ISO 8601 时间（未发布时 null）；components 为该渠道可用组件/平台条目，release_notes 为说明链接或 null，security_update 为是否包含安全更新。previous_stable 为上一份稳定清单的已签名、不可变发行地址与版本（对象或 null），rollback_supported 表示是否为该版本保留了已验证的回退包。

每个组件条目：id、version、min_app_version（主程序）、platforms（至少 os=windows、arch=x64 或 arm64、min_build）、dependencies（组件 id、允许的版本范围）、asset（url、bytes、sha256）、release_notes、security_update、rollback_supported。主程序 id 为 app；引擎、模型和运行时可分别使用 rapidocr-engine、tesseract-engine、ocr-zh-model、ocr-en-model、onnx-runtime；不兼容独立替换的组件捆绑成一个兼容包。下载包建议命名为 haorui-<component>-<version>-windows-<arch>.zip，安装版主程序可用 .exe；放在本仓库按版本固定的 GitHub Releases，禁止使用浮动下载链接。

## 验证及回退

- 整个清单下载后先限制响应大小与超时；非空更新清单必须先验证独立数字签名，再进入版本判断。可信密钥由客户端固定信任，不接受清单自行提供的新密钥。签名信封位置、算法、固定公钥及轮换流程须先在主程序和发布端共同确认；当前均未启用。signing 记录 scheme、key_id 和 signature_url，均为 null 时不能安装。只接受允许的 HTTPS 下载地址，重定向也要符合明确允许列表；下载后验证字节数、SHA-256 和发布包签名。GitHub 提交的 Verified 标志不能替代更新签名。
- 未知版本、未签名、校验失败、系统版本/架构不符、依赖缺失或不满足、版本倒退、一组包验证不全：均保留当前版本。拒绝路径穿越、绝对路径、链接及超出配额的压缩包；在线和离线采用同一校验流程。
- 停止转换且更新件不被占用时，才允许在用户指定的非系统盘工作目录暂存并切换；保留设置、断点与上一已签名版本，切换后做启动和离线识别自检，失败回退并保留日志。只有显式回退或安装自检失败才可安装经验证的上一稳定版。
- 不上传原 PDF、识别正文、用户设置或硬件信息。候选→内测→正式；正式清单或二进制须单独批准，候选工作流不可有公开仓库写入权限。

## 联调验收

至少覆盖空清单、网络不可用、未知 schema、无签名/坏签名、错误散列、错误架构、依赖不符、转换中的阻止升级、失败回退、离线安装。没有主程序适配与真机结果前，不公开任何安装包，也不宣称已具备在线更新。
