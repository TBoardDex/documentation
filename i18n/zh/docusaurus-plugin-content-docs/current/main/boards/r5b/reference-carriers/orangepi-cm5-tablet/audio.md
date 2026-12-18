---
title: "音频"
sidebar_label: "音频"
sidebar_position: 3
slug: "/r5b-orangepi-cm5-tablet-audio"
---

# 音频

codec 是 I2C3（`0x11`）上的 **ES8388**，外加 I2C1 上的两个 Awinic AW87xxx 喇叭
功放，由 `i2s2_2ch` 绑定：

```dts
&i2c3 {
    es8388: es8388@11 {
        compatible = "everest,es8388", "everest,es8323";
        reg = <0x11>;
        clocks = <&mclkout_i2s2>;
        assigned-clock-rates = <12288000>;
    };
};
&i2c1 {
    aw87xxx_pa1: aw87xxx_pa1@59 { compatible = "awinic,aw87xxx_pa"; reg = <0x59>; };
    aw87xxx_pa2: aw87xxx_pa2@5a { compatible = "awinic,aw87xxx_pa"; reg = <0x5a>; };
};

es8388_sound: es8388-sound {
    compatible = "rockchip,multicodecs-card";
    rockchip,card-name = "rockchip,es8388";
    hp-det-gpio = <&gpio3 RK_PC6 GPIO_ACTIVE_HIGH>;
    rockchip,aux-devs = <&aw87xxx_pa1 &aw87xxx_pa2>;
    rockchip,format = "i2s";
    rockchip,mclk-fs = <256>;
    rockchip,cpu = <&i2s2_2ch>;
    rockchip,codec = <&es8388>;
    rockchip,audio-routing =
        "Headphone", "LOUT1",
        "Headphone", "ROUT1",
        "LINPUT1", "Main Mic",
        "RINPUT1", "Headset Mic";
};
```

| 项目 | 节点 / GPIO |
|---|---|
| Codec | I2C3 上的 `es8388@11`，MCLK = `mclkout_i2s2` 12.288 MHz |
| 喇叭功放 | I2C1 上的 `aw87xxx_pa1/2@59/5a` |
| 声卡 | `es8388_sound`，CPU `&i2s2_2ch`，耳机检测 GPIO3_C6 |
