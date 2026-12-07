# AutoNodes 每日报告

生成时间：2026-12-07 07:03:52

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | critical |
| 健康检查通过 | False |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 124255 |
| 去重后节点数 | 58773 |
| TCP 可达数 | 3000 |
| 真测通过数 | 68 |
| verified 输出数 | 68 |
| global 输出数 | 70 |
| all 输出数 | 58773 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 30.1 |
| fetch | 5.0 |
| generate | 18.5 |
| geo | 1.7 |
| probe | 89.8 |
| real_test | 58.2 |
| tcp | 205.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 7 | 7 | 0 | 100.0% |
| http | 23 | 22 | 1 | 95.7% |
| hysteria2 | 12 | 12 | 0 | 100.0% |
| shadowsocks | 311 | 253 | 58 | 81.4% |
| socks | 2 | 2 | 0 | 100.0% |
| trojan | 1 | 1 | 0 | 100.0% |
| vless | 1 | 0 | 1 | 0.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 39 |
| 204:ClientOSError | 4 |
| speed:status | 4 |
| 204:TimeoutError | 3 |
| cn-block:ClientOSError | 2 |
| cn-block:TimeoutError | 2 |
| speed:TimeoutError | 2 |
| 204:ProxyError | 2 |
| geo:ClientOSError | 1 |
| geo:TimeoutError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 16205 |
| ConnectionRefusedError | 2522 |
| gaierror | 682 |
| OSError | 330 |
| SSRFBlocked | 6 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.939 | prefer | 23 | 0.957 | 475 |
| dragon | 0.897 | prefer | 325 | 0.818 | 44663 |
| ripaojiedian-freenode | 0.478 | observe | 6 | 1.0 | 16 |
| Au1rxx-base64 | 0.381 | observe | 2 | 1.0 | 1743 |
| tg-oneclickvpnkeys | 0.259 | observe | 1 | 1.0 | 89 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4731 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3997 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12174 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8516 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5418 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| tg-golestan_vpn | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 490 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 485 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 368 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 346 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 345 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 337 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 315 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 310 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 234 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 221 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| dragon | 0.818 | 266 | 59 | 325 |
| ermaozi | 0.957 | 22 | 1 | 23 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| Au1rxx-base64 | 1.0 | 2 | 0 | 2 |
| ripaojiedian-freenode | 1.0 | 6 | 0 | 6 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44663 | yes | 4.35 | 0 |
| mheidari-all | 15217 | yes | 3.26 | 0 |
| SoliSpirit-all | 12174 | yes | 2.27 | 0 |
| Surfboard-tg-mixed | 8516 | yes | 2.14 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.58 | 0 |
| barry-far-vless | 5629 | yes | 0.39 | 0 |
| Surfboard-tg-vless | 5418 | yes | 2.25 | 0 |
| 10ium-ScrapeCategorize-Vless | 4731 | yes | 1.03 | 0 |
| mahdibland-V2RayAggregator | 4473 | yes | 1.68 | 0 |
| MatinGhanbari-all-sub | 3997 | yes | 0.88 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 低通过率协议
| 协议 | 通过率 |
| --- | --- |
| vless | 0.0 |

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 39 |
| 204 | 9 |
| speed | 6 |
| cn-block | 4 |
| geo | 2 |
