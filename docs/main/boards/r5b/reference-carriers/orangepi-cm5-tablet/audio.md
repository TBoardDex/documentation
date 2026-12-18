---
title: "Audio"
sidebar_label: "Audio"
sidebar_position: 3
slug: "/r5b-orangepi-cm5-tablet-audio"
---

# Audio

The codec is an **ES8388** on I2C3 (`0x11`) with two Awinic AW87xxx speaker
amplifiers on I2C1, bound by `i2s2_2ch`:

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

| Item | Node / GPIO |
|---|---|
| Codec | `es8388@11` on I2C3, MCLK = `mclkout_i2s2` 12.288 MHz |
| Speaker amp | `aw87xxx_pa1/2@59/5a` on I2C1 |
| Sound card | `es8388_sound`, CPU `&i2s2_2ch`, headphone detect GPIO3_C6 |
