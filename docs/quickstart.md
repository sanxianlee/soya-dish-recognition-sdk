# 快速接入

## 环境要求

| 项目 | 要求 |
|---|---|
| 芯片 | RK3568 / RK3576 / RK3572 |
| ABI | arm64-v8a |
| Android | minSdkVersion 24，Java 8 |
| 权限 | 宿主负责相机运行时权限；在线激活需要网络权限 |

SDK 自动识别芯片并选模型，**宿主不得手动指定或替换模型**。

## 1. 放入 AAR

```groovy
dependencies {
    implementation files('libs/mego-dish-core-<版本>.aar')   // 试用包内提供
}
```

## 2. 调用顺序

所有主要调用放在后台线程：

```java
ExecutorService executor = Executors.newSingleThreadExecutor();
executor.execute(() -> {
    DishRecognitionManager sdk = DishRecognitionManager.getInstance(getApplicationContext());
    if (!sdk.isActivated()) {
        ActivationResult activation = sdk.activate(activationCode);
        if (!activation.ok) {
            throw new IllegalStateException("激活失败：" + activation.code + " " + activation.message);
        }
    }
    EngineInitResult init = sdk.initEngines();
    if (!init.ready) {
        throw new IllegalStateException("识别引擎未就绪");
    }
    sdk.loadLibrary();
    RecognitionResult result = sdk.recognize(jpegBytes);
});
```

## 3. 几条关键规则

- 初始化、底库加载、识别、注册、学习、查询、删除都要求设备已激活。
- `loadLibrary()` 成功之前，识别、注册、学习、样本管理都被阻止。
- `dishId` 是稳定业务主键；`dishName` 只用于本机展示，不参与识别和学习。
- 白名单识别：传入当天菜单的 `dishId` 列表，只在这些菜里找；低于阈值仍保留候选并标记为"待确认"。传 `null` 或空列表则走全库识别。
- 本机删除不会传播到其它设备。
- 除在线激活外，其它调用不发起网络请求。

## 4. 学习

- 现场新菜：注册并采样入库。
- 识别错了：纠正学习，只更新本机底库向量。
- 结算学习：结算确认后把确认结果沉淀进底库。

完整 API、错误码和集成步骤随试用包提供。申请方式见 [README](../README.md#申请试用)。
