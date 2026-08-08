<div align="center">

# 🍕 Pizza Restaurant

### A sleek Windows desktop app for building, pricing, and queuing pizza orders in real time

[![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-WinForms-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![DevExpress](https://img.shields.io/badge/UI-DevExpress%20v23.1-FF7200?style=for-the-badge)](https://www.devexpress.com/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Language](https://img.shields.io/badge/UI%20Language-Arabic%20(RTL)-1E90FF?style=for-the-badge)](#)

<br/>

**Pizza Restaurant** is a point-of-sale style desktop application that lets a cashier build a custom
pizza — size, crust, toppings, and dine-in/takeout — see the live price update instantly, and send the
order into a kitchen queue for tracking and fulfillment.

</div>

---

## 📸 Screenshots

<div align="center">

### 🍕 Build Your Own Pizza — Order Screen

![Pizza order builder screen](https://github.com/osamasu/Pizza-Resturant/assets/97795269/29caf9d9-27a0-4d78-9b77-6ef06ae29f18)

*Pick a size, crust, toppings, and eat-in/takeout — the bill panel on the left updates live.*

<br/>

### 🧾 Orders Queue — Kitchen View

![Orders queue screen](https://github.com/osamasu/Pizza-Resturant/assets/97795269/abad81c5-aa0a-41b3-a39d-263f8ef01fdc)

*Every submitted order lands in a searchable, groupable grid; mark an order "Cooked" to clear it from the queue.*

</div>

---

## ✨ Features

- 🍕 **Build-your-own pizza flow** — choose size (Small / Medium / Large), crust (Thin / Thick), and up
  to 6 toppings (Cheese, Tomato, Onion, Olive, Mushroom, Pepper).
- 🍽️ **Dine-in or takeout** toggle for every order.
- 💰 **Live price calculation** — size, crust, and each topping carry their own price, summed instantly
  as selections change.
- 🎟️ **Auto-generated order numbers & timestamps** for every ticket.
- 📋 **Kitchen orders queue** — a dedicated grid view (powered by `DevExpress.XtraGrid`) listing every
  pending order with full details, groupable by any column.
- ✅ **"Order Cooked" workflow** to dequeue and complete orders one at a time.
- 🌐 **Right-to-left Arabic UI** with a polished DevExpress "Office 2019 White" skin.
- 🖥️ **DPI-aware WinForms UI** for crisp rendering on modern high-resolution displays.

---

## 🛠️ Tech Stack

| Layer         | Technology                                   |
|---------------|-----------------------------------------------|
| Language      | C#                                              |
| Framework     | .NET Framework 4.8 (WinForms)                   |
| UI Components | [DevExpress WinForms v23.1](https://www.devexpress.com/products/net/controls/winforms/) (`XtraEditors`, `XtraGrid`, `XtraLayout`, `XtraBars`, `XtraCharts`) |
| Data          | In-memory `Queue<clsPizza>` order queue         |
| Platform      | Windows                                         |

---

## 📁 Project Structure

```
Pizza-Resturant/
├── Pizza Main.cs / .Designer.cs / .resx     # Main order-builder form
├── OrdersQueueFrm.cs / .Designer.cs / .resx # Kitchen orders queue form
├── clsPizza.cs                              # Order data model
├── Program.cs                               # Application entry point
├── Resources/                               # Icons & images used by the UI
├── Pizza.csproj                             # Project file
└── Pizza.sln                                # Solution file
```

---

## 🚀 Getting Started

### Prerequisites

- Windows OS
- [Visual Studio 2019/2022](https://visualstudio.microsoft.com/) with the **.NET desktop development**
  workload
- [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [DevExpress WinForms v23.1](https://www.devexpress.com/products/net/controls/winforms/) components
  installed (required to build — the project references `DevExpress.*.v23.1` assemblies)

### Build & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/osamasu/Pizza-Resturant.git
   ```
2. **Open the solution**
   ```
   Pizza.sln
   ```
   in Visual Studio.
3. **Restore/verify** the DevExpress references resolve (install the matching DevExpress version if
   Visual Studio reports missing references).
4. **Build & Run** (`F5`) — the main order screen will launch.

---

## 🎮 Usage

1. On the main screen, select a **size**, **crust type**, and any **toppings** — the price and summary
   panel update live.
2. Choose **Dine-in** or **Takeout**.
3. Click **Order Pizza** to lock in the order and push it to the queue.
4. Click **Orders Queue** to open the kitchen view, review pending orders, and click **Order Cooked**
   once an order is complete.
5. Click **New Order** to reset the form and start the next ticket.

---

## 🗺️ Roadmap

- [ ] Persist orders to disk / a database (currently held in-memory for the app's lifetime)
- [ ] Printable receipts
- [ ] Multi-language UI toggle (Arabic / English)
- [ ] Order history & basic sales reporting (DevExpress Charts is already referenced)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome — feel free to open an
[issue](https://github.com/osamasu/Pizza-Resturant/issues) or submit a pull request.

---

<div align="center">

Made with 🍕 by [**osamasu**](https://github.com/osamasu)

</div>
