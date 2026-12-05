# AutoNodes 每日报告

生成时间：2026-12-05 20:09:01

## 摘要

| 指标 | 值 |
| --- | --- |
| 健康状态 | warning |
| 健康检查通过 | True |
| 健康源数量 | 87/108 |
| 清理建议：禁用/降权 | 20/0 |
| 清理建议：优先/观察 | 2/86 |
| 原始节点数 | 123821 |
| 去重后节点数 | 59376 |
| TCP 可达数 | 3000 |
| 真测通过数 | 71 |
| verified 输出数 | 71 |
| global 输出数 | 73 |
| all 输出数 | 59376 |
| all 输出模式 | full |

## 阶段耗时

| 阶段 | 秒 |
| --- | --- |
| china_check | 25.8 |
| fetch | 5.4 |
| generate | 18.6 |
| geo | 0.9 |
| probe | 96.7 |
| real_test | 58.4 |
| tcp | 177.7 |
| write_verified | 0.0 |

## 协议通过率

| 协议 | 已测 | 通过 | 失败 | 通过率 |
| --- | --- | --- | --- | --- |
| anytls | 8 | 5 | 3 | 62.5% |
| http | 16 | 16 | 0 | 100.0% |
| hysteria2 | 18 | 14 | 4 | 77.8% |
| shadowsocks | 240 | 176 | 64 | 73.3% |
| vless | 17 | 7 | 10 | 41.2% |
| vmess | 1 | 1 | 0 | 100.0% |

## 主要真测错误

| 错误 | 数量 |
| --- | --- |
| test_one_timeout:15.0s | 62 |
| speed:TimeoutError | 6 |
| 204:ClientOSError | 3 |
| cn-block:ClientOSError | 2 |
| speed:ClientOSError | 2 |
| 204:ProxyError | 2 |
| sing-box exited 1: [31mFATAL[0m[0000] start service: start inbound: start inbound/socks[socks-in]: listen tcp 127.0.0.1:42484: bind: address already in use | 1 |
| 204:TimeoutError | 1 |
| cn-block:TimeoutError | 1 |
| cn-block:ProxyError | 1 |

## TCP 预筛选错误

| 错误 | 数量 |
| --- | --- |
| TimeoutError | 14812 |
| ConnectionRefusedError | 2835 |
| gaierror | 1616 |
| OSError | 641 |
| SSRFBlocked | 4 |

## 高评分订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 解析数 |
| --- | --- | --- | --- | --- | --- |
| ermaozi | 0.837 | prefer | 16 | 1.0 | 385 |
| dragon | 0.793 | prefer | 280 | 0.714 | 45153 |
| ermaozi-get_subscribe | 0.324 | observe | 2 | 1.0 | 311 |
| tg-oneclickvpnkeys | 0.259 | observe | 1 | 1.0 | 108 |
| 10ium-ScrapeCategorize-Vless | 0.255 | observe | 0 | None | 4657 |
| MatinGhanbari-all-sub | 0.255 | observe | 0 | None | 3998 |
| SoliSpirit-all | 0.255 | observe | 0 | None | 12238 |
| Surfboard-tg-mixed | 0.255 | observe | 0 | None | 8216 |
| Surfboard-tg-vless | 0.255 | observe | 0 | None | 5315 |
| barry-far-vless | 0.255 | observe | 0 | None | 5534 |

## 需关注订阅源

| 订阅源 | 评分 | 建议 | 已测 | 通过率 | 连续死亡 | 解析数 |
| --- | --- | --- | --- | --- | --- | --- |
| tg-LonUp_M | 0.025 | observe | 0 | None | 1 | 0 |
| Mr8AHAL | 0.175 | observe | 0 | None | 0 | 1 |
| Pawdroid | 0.175 | observe | 0 | None | 0 | 7 |
| ninja-hy2 | 0.175 | observe | 0 | None | 0 | 3 |
| ninja-tuic | 0.175 | observe | 0 | None | 0 | 1 |
| tg-Ahmedhamoomi_Servers | 0.175 | observe | 0 | None | 0 | 2 |
| tg-BESTFORBEST66 | 0.175 | observe | 0 | None | 0 | 8 |
| tg-DarkVPNpro | 0.175 | observe | 0 | None | 0 | 11 |
| tg-GrizzlyVPN | 0.175 | observe | 0 | None | 0 | 1 |
| tg-ShadowsocksM | 0.175 | observe | 0 | None | 0 | 4 |

## 订阅源清理建议

| 分类 | 订阅源 | 评分 | 已测 | 通过率 | 连续死亡 | 原因 |
| --- | --- | --- | --- | --- | --- | --- |
| disable | tg-Letiranbreath | 0.0 | 0 | None | 487 | 连续死亡次数 >= 2 |
| disable | snakem982 | 0.0 | 0 | None | 482 | 连续死亡次数 >= 2 |
| disable | tg-ernoxin_shop | 0.0 | 0 | None | 365 | 连续死亡次数 >= 2 |
| disable | abc-configs-readme-latest30 | 0.0 | 0 | None | 343 | 连续死亡次数 >= 2 |
| disable | tg-abc_configs | 0.0 | 0 | None | 342 | 连续死亡次数 >= 2 |
| disable | tg-Parsashonam | 0.0 | 0 | None | 334 | 连续死亡次数 >= 2 |
| disable | nscl5-all | 0.0 | 0 | None | 312 | 连续死亡次数 >= 2 |
| disable | mfuu-v2ray | 0.0 | 0 | None | 307 | 连续死亡次数 >= 2 |
| disable | tg-CaV2ray | 0.0 | 0 | None | 231 | 连续死亡次数 >= 2 |
| disable | tg-AzadNet | 0.0 | 0 | None | 218 | 连续死亡次数 >= 2 |

## 真测通过率较低的订阅源

| 订阅源 | 通过率 | 通过 | 失败 | 已测 |
| --- | --- | --- | --- | --- |
| Au1rxx-base64 | 0.0 | 0 | 1 | 1 |
| dragon | 0.714 | 200 | 80 | 280 |
| tg-oneclickvpnkeys | 1.0 | 1 | 0 | 1 |
| ermaozi-get_subscribe | 1.0 | 2 | 0 | 2 |
| ermaozi | 1.0 | 16 | 0 | 16 |

## 解析节点数较高的订阅源

| 订阅源 | 节点数 | 是否正常 | 耗时 | 连续死亡 |
| --- | --- | --- | --- | --- |
| dragon | 45153 | yes | 4.92 | 0 |
| mheidari-all | 14828 | yes | 3.69 | 0 |
| SoliSpirit-all | 12238 | yes | 2.21 | 0 |
| Surfboard-tg-mixed | 8216 | yes | 2.14 | 0 |
| xiaoji235-airport-v2ray-all | 6752 | yes | 1.59 | 0 |
| barry-far-vless | 5534 | yes | 1.97 | 0 |
| Surfboard-tg-vless | 5315 | yes | 2.42 | 0 |
| 10ium-ScrapeCategorize-Vless | 4657 | yes | 1.66 | 0 |
| mahdibland-V2RayAggregator | 4437 | yes | 1.85 | 0 |
| MatinGhanbari-all-sub | 3998 | yes | 1.86 | 0 |

## 趋势报警

无趋势报警。

## 健康报警

### 真测错误报警
| 错误 | 数量 |
| --- | --- |
| test_one_timeout | 62 |
| speed | 8 |
| 204 | 6 |
| cn-block | 4 |
| sing-box exited 1 | 1 |
