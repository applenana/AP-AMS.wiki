# 欢迎来到 AP-AMS 百科文档

AP-AMS 是什么 | What is AP-AMS?

AP-AMS 是一个适用于所有拓竹机型的自动换色系统，其原理参考了 [YBA](https://makerworld.com/zh/@YBA0312) 的换色系统。通过与拓竹 [MQTT](./术语解释#mqtt) 通讯，AP-AMS 能够准确判断何时需要换色以及需要更换的颜色。

在功能上，AP-AMS 与拓竹的 AMS-LITE 相似：在换料过程中夹紧耗材进行抽送，而在打印过程中松开耗材，使用近端挤出机输送耗材。

需要注意的是，AP-AMS 是一个完整的系统，而不仅仅是一个挤出机！

## 技术分支

目前，该项目提供三条技术路线分支供选择，每条分支都可以实现自动换色功能，但各有优劣。应当根据需求选择合适的分支进行制作。

每条分支所实现的AP-AMS系统都由挤出机、控制板和软件系统三部分组成。不同部分间可以两两组合。

以下是三个分支的具体介绍和对比。请根据需求选择一个分支，并按照具体说明进行操作。

### 1. HA 分支

通过 [Home Assistant (HA)](./术语解释#home-assistant-ha) 控制系统集成，实现自动化控制。

![HA 分支架构](https://github.com/user-attachments/assets/e7321858-23d2-483d-8929-afe527c6a99d)

- **适用机型**：支持所有拓竹机型。
- **颜色数**：理论上不限制颜色数。
- **操作要求**：需手动修改耗材 [G-Code](./术语解释#g-code)，并且需要已搭建的 Home Assistant 环境。
- **优点**：
  - 支持无限颜色通道。
  - 适用所有拓竹机型。
- **缺点**：
  - **A系列由于暂停bug**_每盘打印换料次数不能超过 30-41 次_。
  - 需要搭建 HA 环境，配置较为复杂。
  - 需修改耗材 G-Code。

### 2. 串口分支

![串口分支架构](https://github.com/user-attachments/assets/7cfe1b10-748f-4651-a65d-d29b36cbc71c)

- **适用机型**：支持所有拓竹机型。
- **颜色数**：理论上不限制颜色数。
- **操作要求**：需手动修改耗材 [G-Code](./术语解释#g-code)。
- **优点**：
  - 适用所有拓竹机型。
  - 支持无限颜色通道。
- **缺点**：
  - **A系列由于暂停bug**_每盘打印换料次数不能超过 30-41 次_。
  - 需要修改耗材 G-Code。

### 3. FakeAMSLite 分支

![FakeAMSLite 分支架构](https://github.com/user-attachments/assets/c220842c-86fd-48d2-a417-f56eee7e88fc)

模拟官方 AMS 功能，与其使用方式几乎相同。

- **适用机型**：仅支持拓竹 A 系列机型。
- **颜色数**：最多支持 4 色。
- **操作要求**：需连接额外的 AMS 模拟主机 ([AMCU](./术语解释#amcu-主控板)) 进行材料切换。
- **优点**：
  - 操作简单，无需手动修改 [G-Code](./术语解释#g-code)。
  - 无需搭建 MQTT 服务器。
- **缺点**：
  - 仅适用 A 系列机型。
  - 仅支持最多 4 色材料。
  - 需要额外的 AMCU 主控板，增加硬件成本。

### 对比总结

<table>
  <tr>
    <th colspan="2">特性</th>
    <th><b>HA</b></th>
    <th><b>串口</b></th>
    <th><b>FakeAMSLite</b></th>
  </tr>
  <tr>
    <td rowspan="3" align="center">挤出机</td>
    <td>AP-AMS 挤出机[N20]（作者：苹果香蕉泥）</td>
    <td align="center">✅支持</td>
    <td align="center">✅支持</td>
    <td align="center">❌不支持</td>
  </tr>
  <tr>
    <td>AP-AMS-全能一体机（作者：苹果香蕉泥）</td>
    <td align="center">✅支持</td>
    <td align="center">✅支持</td>
    <td align="center">❌不支持</td>
  </tr>
  <tr>
    <td>手搓 AMS 自制 AMS（作者：括号）</td>
    <td align="center">✅支持</td>
    <td align="center">✅支持</td>
    <td align="center">✅支持</td>
  </tr>
  <tr>
    <td rowspan="2" align="center">控制板</td>
    <td>需要的控制板数量</td>
    <td>每个颜色通道一块<a href="./术语解释#ap-ams-控制板-从机板">从机控制板</a></td>
    <td>每个颜色通道一块从机控制板</td>
    <td>每个颜色通道一块从机控制板 + 一个 AMCU 主控板</td>
  </tr>
  <tr>
    <td>是否控制板直接接在打印机</td>
    <td align="center">否</td>
    <td align="center">否</td>
    <td align="center">是</td>
  </tr>
  <tr>
    <td rowspan="2" align="center">软件系统</td>
    <td>是否需要搭建 MQTT 服务器</td>
    <td align="center">是，同时需要一个已经搭建好的 Home Assistant 配合</td>
    <td align="center">是</td>
    <td align="center">否，和打印机接在一起就能用</td>
  </tr>
  <tr>
    <td>是否需要更改材料 G-Code</td>
    <td align="center">是</td>
    <td align="center">是</td>
    <td align="center">否</td>
  </tr>
  <tr>
    <td colspan="2" align="center">优点</td>
    <td>
        <ul>
            <li>省一个 AMCU 控制板</li>
            <li>可以支持拓竹所有机型以及支持无限个颜色通道</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>省一个 AMCU 控制板</li>
            <li>可以支持拓竹所有机型以及支持无限个颜色通道</li>
        </ul>
    </td>
    <td>
        <ul>
            <li>操作和原生 AMS 几乎一模一样，简单、稳定</li>
            <li>不需要修改耗材 G-Code</li>
            <li>不需要搭建 MQTT 服务器</li>
        </ul>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">缺点</td>
    <td>
        <ul>
            <li><b><i>**A系列由于暂停bug**_每盘打印换料次数不能超过 30-41 次_</i></b></li>
            <li>需要修改耗材 G-Code</li>
            <li>需要搭建 MQTT 服务器</li>
            <li>需要 Home Assistant 环境</li>
            <li>配置和使用起来略微繁琐</li>
        </ul>
    </td>
    <td>
      <ul>
        <li><b><i>**A系列由于暂停bug**_每盘打印换料次数不能超过 30-41 次_</i></b></li>
          <li>需要修改耗材 G-Code</li>
          <li>需要搭建 MQTT 服务器</li>
          <li>配置和使用起来略微繁琐</li>
    </td>
    <td>
      <ul>
          <li>仅支持 A 系列机型</li>
          <li>仅支持最多 4 色打印</li>
          <li>相较于另外两个分支，需要额外的一块 AMCU 主控板</li>
        </ul>
    </td>
  </tr>
</table>

### 用户选择建议

如果你是拓竹 A 系列机型用户，且只需要最多 4 色打印，那么建议选择 FakeAMSLite 分支。

如果你是其他机型用户，且需要的换料次数较多，那么建议你购买正版 AMS。
