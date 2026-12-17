# XamTreeGrid ノードを初期状態で全展開する (イベント制御版)

XamTreeGrid のノードを、表示した時点ですべて展開するサンプルです。
`InitializeRecord` イベントで、各 `DataRecord` の `IsExpanded` を `true` にします。
階層データは、`Employee` が部下 (`Subordinates`) を持つ形で、ViewModel が乱数で作っています。

詳しい解説は、KB 記事「[XamTreeGrid ノードを初期状態で全展開する (イベント制御版)](https://kb.jp.infragistics.com/?p=2185)」を参照してください。

## ポイント

- [MainWindow.xaml.cs](KB2185-XamTreeGrid-ExpandNodesByHandlingEvent/MainWindow.xaml.cs): `xamTreeGrid1_InitializeRecord` で、レコードを `DataRecord` として取り出し、`IsExpanded = true` にしています。
- [MainWindow.xaml](KB2185-XamTreeGrid-ExpandNodesByHandlingEvent/MainWindow.xaml): `XamTreeGrid` の `InitializeRecord` にイベントハンドラーを割り当てています。
- [Employee.cs](KB2185-XamTreeGrid-ExpandNodesByHandlingEvent/Model/Employee.cs): `Subordinates` で子のノードを表すモデルです。

## 実行方法

Visual Studio でソリューション `KB2185-XamTreeGrid-ExpandNodesByHandlingEvent.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 19.2 のアセンブリ (`InfragisticsWPF4.*`) を参照しています。Infragistics のアセンブリはリポジトリに含めていないため、Ultimate UI for WPF をインストールするなどして、参照を解決してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
