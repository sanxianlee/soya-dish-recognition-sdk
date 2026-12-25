# SOYA 菜品识别 SDK · 食堂自助结算 / 打餐 · RK3568 / RK3576 / RK3572 端侧离线

> 在 Android 设备本地完成碗碟检测、菜品识别、现场学习。菜单换了，在设备上采几张样本就能认，不用等后台重新训练、等新版模型下发。
> 面向团餐食堂自助结算、智慧食堂、称重打餐设备的整机厂商和方案商。

[申请试用](#申请试用) ｜ [接入步骤](docs/quickstart.md) ｜ [适用与不适用](docs/fit.md)

**咨询 / 试用**：电话、微信 +86 13512710618 ｜ 邮箱 sanxian.li@qq.com ｜ [扫码加微信](#扫码加微信)

---

## 解决什么问题

食堂菜品识别和普通商品识别不一样：同一道菜每次盛出来份量、摆盘、汤汁都不同，一个托盘上还有三五样菜加主食和汤，菜单每周都在换。常见的"拍样张、后台训练、下发模型"的做法跟不上菜单变化，新菜上线要等几天。

SOYA 菜品识别 SDK 的做法：

1. **先找碗碟，再逐格识别**，不是对整张图做单标签分类。
2. **识别底库放在设备本地**，现场学习只更新本机底库向量，不改推理模型，不依赖云端。
3. **菜单每天变，采样当场入库**：新菜、换盘、纠错都在设备上做，立刻可用。
4. **白名单识别**：宿主传入当天菜单，只在今天会出现的菜里找答案，并给出"菜单外最像的一道"作提示，减少把别的菜误认成今天的菜。
5. **拒识而不是硬猜**：分数不够时标记为待确认，保留候选，方便人工确认。

## 规格

| 项目 | 内容 |
|---|---|
| 芯片 | 瑞芯微 RK3568、RK3576、RK3572，同一个 AAR 自动识别芯片并加载对应模型 |
| 系统 | Android 7.0（API 24）及以上，arm64-v8a |
| 交付 | 单个原生 AAR，另有原生 Java Demo 源码和 Flutter 适配包 |
| 联网 | 只有宿主主动调用在线激活时联网一次；初始化、识别、注册、学习、删除都在本机完成 |
| 能力 | 碗碟检测、菜品识别、注册、纠正学习、结算学习、学习库管理、菜品 ID 白名单识别 |
| 授权 | 一机一码激活 |

## 能力边界（先看这个）

- 官网和这里**不公布**准确率数字：菜品识别的表现取决于餐具是否统一、机位、光照、菜单结构，必须在你的现场用你的菜样本评估。
- 常见的稳妥做法是先"识别 + 人工确认"上线，积累一段真实数据后，再决定能不能提高自动化程度、能不能直接扣费。
- 餐具规格、颜色、分格方式统一，会明显降低识别难度，这通常是团餐结算项目里性价比最高的现场改造。
- 学习只更新本机的识别底库，不训练或修改推理模型；本机的删除不会传播到其它设备。

## 快速接入

```java
DishRecognitionManager sdk = DishRecognitionManager.getInstance(getApplicationContext());
if (!sdk.isActivated()) {
    ActivationResult r = sdk.activate(activationCode);   // 试用码向我们申请
    if (!r.ok) throw new IllegalStateException(r.message);
}
EngineInitResult init = sdk.initEngines();                 // 无参，自动选芯片模型
sdk.loadLibrary();                                         // 加载本机识别底库
RecognitionResult result = sdk.recognize(jpegBytes);       // 后台线程调用
```

完整步骤见 [docs/quickstart.md](docs/quickstart.md)。

## 申请试用

把下面信息发给我们，回复试用激活码、AAR 和 Demo：

- 公司名称、场景（自助结算 / 打餐 / 留样 / 其他）、预计数量
- 主板型号（RK3568 / RK3576 / RK3572）和餐具情况（是否统一）

| 方式 | 联系 |
|---|---|
| 电话 / 微信 | 13512710618 |
| 邮箱 | sanxian.li@qq.com |
| 官网 | [www.soya-ai.com/dish-recognition](https://www.soya-ai.com/dish-recognition/?utm_source=github&utm_medium=readme&utm_campaign=dish) |
| GitHub | 提 [试用申请 Issue](../../issues/new?template=trial.yml)（不要在公开 Issue 里留手机号） |

### 扫码加微信

发几张现场照片，帮你判断能不能做。

<img src="https://www.soya-ai.com/images/wechat-qr.png" width="180" alt="算芽微信二维码">

## 关于我们

算芽 SOYA AI，专注视觉识别与边缘 AI 的算法公司，位于广州。产品线覆盖人脸识别、菜品识别、商品识别、明厨亮灶 AI 盒子、晨检手部检测、餐余浪费检测，算法自研，已在食堂、零售、食品安全监管等场景的 1000+ 客户现场落地运行。

本仓库只放文档和示例，SDK 本体与模型不开源，按设备授权。
