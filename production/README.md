# 生产文件

本目录保存已经过审核、可以交给 PCB/SMT 厂商的版本化导出文件。建议每个硬件版本使用
独立子目录，例如：

```text
production/
└── hw-v1.0.0/
    ├── controller/
    │   ├── gerber.zip
    │   ├── bom.csv
    │   └── pick-and-place.csv
    ├── led-matrix/
    │   ├── gerber.zip
    │   ├── bom.csv
    │   └── pick-and-place.csv
    ├── schematic-controller.pdf
    ├── schematic-led-matrix.pdf
    └── SHA256SUMS.txt
```

不要直接手工修改导出文件；应修改 `eda/` 中对应的灯板或驱动板工程、重新执行 ERC/DRC，
再完整导出。上传前确认两块板的连接定义一致，并分别检查板框、层叠、过孔、阻焊、器件面、
坐标原点和 BOM/坐标文件中的器件数量。
