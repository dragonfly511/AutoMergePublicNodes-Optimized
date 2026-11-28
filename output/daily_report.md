# AutoNodes 每日报告

生成时间：2026-11-28 19:49:44

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 86/108 |
| 清理建议：禁用/降权 | 19/0 |
| 清理建议：优先/观察 | 2/87 |
| 原始节点数 | 122649 |
| 去重后节点数 | 58094 |
| TCP 可达数 | 3000 |
| 真测通过数 | 80 |
| verified 输出数 | 80 |
| global 输出数 | 82 |
| all 输出数 | 58094 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 27.4 |
| fetch | 8.2 |
| generate | 30.2 |
| geo | 3.2 |
| probe | 112.4 |
| real_test | 48.0 |
| tcp | 203.9 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| http | 20 | 20 | 0 | 100.0% |
| hysteria2 | 12 | 10 | 2 | 83.3% |
| shadowsocks | 225 | 188 | 37 | 83.6% |
| socks | 5 | 2 | 3 | 40.0% |
| trojan | 6 | 2 | 4 | 33.3% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 28 |
| 204:ClientOSError | 5 |
| cn-block:ClientOSError | 4 |
| speed:TimeoutError | 3 |
| 204:TimeoutError | 2 |
| sing-box exited 1: [31mFATAL[0m[0000] start service: start inbound: start inbound/socks[socks-in]: listen tcp 127.0.0.1:44751: bind: address already in use | 1 |
| speed:ClientPayloadError | 1 |
| geo:TimeoutError | 1 |
| 204:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 15780 |
| ConnectionRefusedError | 2540 |
| gaierror | 849 |
| OSError | 355 |
| SSRFBlocked | 5 |
| ConnectionResetError | 2 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.939 | prefer | 19 | 1.0 | 430 |
| dragon | 0.895 | prefer | 246 | 0.817 | 44346 |
| mahdibland-V2RayAggregator | 0.335 | observe | 1 | 1.0 | 4526 |
| mheidari-all | 0.335 | observe | 1 | 1.0 | 14375 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4978 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3996 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 11768 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5365 |
| barry-far-vless | 0.255 | observe | 0 | None | 5545 |
| xiaoji235-airport-v2ray-all | 0.255 | observe | 0 | None | 6752 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| DeltaKronecker-all | 0.025 | observe | 0 | None | 1 | 0 |
| tg-VmessProtocol | 0.025 | observe | 0 | None | 1 | 0 |
| tg-proxy_kafee | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 12 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 477 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 472 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 355 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 333 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 332 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 324 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 302 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 297 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 221 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 208 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Surfboard-tg-mixed | 0.0 | 0 | 1 | 1 |
| dragon | 0.817 | 201 | 45 | 246 |
| mahdibland-V2RayAggregator | 1.0 | 1 | 0 | 1 |
| mheidari-all | 1.0 | 1 | 0 | 1 |
| ermaozi | 1.0 | 19 | 0 | 19 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 44346 | yes | 7.58 | 0 |
| mheidari-all | 14375 | yes | 5.76 | 0 |
| SoliSpirit-all | 11768 | yes | 2.41 | 0 |
| Surfboard-tg-mixed | 8381 | yes | 3.53 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 2.0 | 0 |
| barry-far-vless | 5545 | yes | 1.26 | 0 |
| Surfboard-tg-vless | 5365 | yes | 3.23 | 0 |
| 10ium-ScrapeCategorize-Vless | 4978 | yes | 0.95 | 0 |
| mahdibland-V2RayAggregator | 4526 | yes | 2.98 | 0 |
| MatinGhanbari-all-sub | 3996 | yes | 1.08 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 28 |
| 204 | 8 |
| cn-block | 4 |
| speed | 4 |
| sing-box exited 1 | 1 |
| geo | 1 |
