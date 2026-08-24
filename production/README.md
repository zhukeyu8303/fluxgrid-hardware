# 生产文件

本目录保存已经过审核、可以交给 PCB/SMT 厂商的版本化导出文件。建议每个硬件版本使用
独立子目录，例如：

```text
production/
└── hw-v1.0.0/
    ├── gerber.zip
    ├── bom.csv
    ├── pick-and-place.csv
    ├── schematic.pdf
    └── SHA256SUMS.txt
```

不要直接手工修改导出文件；应修改 `eda/FluxGrid.eprj2`、重新执行 ERC/DRC，再完整导出。
上传前确认板框、层叠、过孔、阻焊、器件面、坐标原点和 BOM/坐标文件中的器件数量一致。
