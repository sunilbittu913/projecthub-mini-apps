# ProjectHub - Mini Apps Platform for Project Management

A native iOS/iPadOS project management application that serves as a host for various project-related mini apps, built for Apple's Mini Apps Partner Program.

## 🎯 Vision

ProjectHub is designed to be a flexible, extensible project management platform where teams can customize their workspace by adding only the mini apps they need. Instead of a bloated all-in-one solution, ProjectHub provides a lightweight core with a marketplace of specialized mini apps.

## 🚀 Key Features

### Host App: ProjectHub (Native iOS/iPadOS)
- **Project & Team Management**: Create projects, invite members, set permissions
- **Mini App Marketplace**: Browse and add mini apps to your projects
- **Unified Dashboard**: See updates from all your mini apps in one place
- **Secure Runtime**: Safe execution environment for mini apps using WKWebView

### First Mini App: SplitExpense
A Splitwise-like expense splitting tool integrated into your projects:
- Track shared expenses within project teams
- Multiple split options (equal, exact amounts, percentages, shares)
- Balance tracking and settlement
- Premium features: Export reports, AI receipt scanning

## 💰 Monetization Strategy

Built for Apple's **Mini Apps Partner Program** with 85% revenue share:

### SplitExpense Premium Features
- **Subscription**: SplitExpense Pro with advanced reports and charts
- **Consumables**: Receipt scan packs using AI parsing

### Platform Revenue
- Host app earns a percentage from mini app in-app purchases
- Creates a sustainable ecosystem for third-party developers

## 🏗️ Architecture

### Host App (Native)
- **Technology**: Swift, SwiftUI
- **Core Components**:
  - User authentication & profile management
  - Project & team management
  - Mini app marketplace UI
  - Secure web view container (WKWebView)
  - JavaScript bridge for mini app communication
  - Advanced Commerce API integration
  - Declared Age Rating API integration

### Mini Apps (Web)
- **Technology**: HTML5, JavaScript (React/Vue/Svelte), CSS
- **Communication**: JavaScript bridge to access host app data
- **Self-contained**: No separate backend, uses host app infrastructure

## 📋 Implementation Roadmap

### Phase 1: Host App Core Development
- [ ] Build native iOS/iPadOS shell
- [ ] Implement user authentication
- [ ] Create project and team management
- [ ] Develop WKWebView container
- [ ] Build JavaScript bridge API
- [ ] Apply for Mini Apps Partner Program
- [ ] Integrate Advanced Commerce API
- [ ] Integrate Declared Age Rating API

### Phase 2: First Mini App Development
- [ ] Develop SplitExpense mini app
- [ ] Implement expense tracking UI
- [ ] Build debt calculation logic
- [ ] Add settlement features
- [ ] Integrate with host app via JavaScript bridge
- [ ] Implement IAP monetization hooks

### Phase 3: Integration & Testing
- [ ] End-to-end testing of host + mini app
- [ ] Test IAP flow with Advanced Commerce API
- [ ] Sandbox testing
- [ ] Security audit
- [ ] Performance optimization

### Phase 4: Launch & Growth
- [ ] Prepare App Store submission
- [ ] Create mini app manifest
- [ ] Submit for App Store review
- [ ] Launch marketing campaign
- [ ] Developer outreach for more mini apps
- [ ] Build mini app SDK documentation

## 🎨 Feature Breakdown

| Component | Feature | Description |
|-----------|---------|-------------|
| **ProjectHub** | Project Creation | Create projects with name and description |
| | Team Management | Invite users by email or username |
| | Mini App Marketplace | Browse and add mini apps to projects |
| | Project Dashboard | Central view of all mini app updates |
| **SplitExpense** | Add Expense | Create expense entries with amount and description |
| | Split Options | Equal, exact amounts, percentage, or shares |
| | Balance View | See who you owe and who owes you |
| | Settle Up | Mark debts as paid |
| | **Premium**: Export Reports | PDF/CSV export (subscription IAP) |
| | **Premium**: Smart Scans | AI receipt scanning (consumable IAP) |

## 🔧 Technical Requirements

### Apple Mini Apps Partner Program Requirements
- ✅ Available on iOS and iPadOS
- ✅ Complies with App Review Guidelines (4.7)
- ✅ Provides mini app manifest
- ✅ Implements Advanced Commerce API
- ✅ Implements Declared Age Rating API
- ✅ Uses Apple In-App Purchase system
- ✅ Implements Send Consumption Information endpoint

### Development Environment
- Xcode 15+
- iOS 17+ / iPadOS 17+
- Swift 5.9+
- Node.js for mini app development

## 📚 Why This Works

1. **Perfect Fit for Mini Apps Program**: Clear separation between host and mini apps, with third-party ecosystem potential
2. **Scalable Ecosystem**: Platform model attracts other developers to build mini apps
3. **Clear Monetization**: Subscriptions and consumables qualify for 15% commission
4. **User-Centric**: Teams customize their workspace with only needed tools
5. **Future-Proof**: Extensible architecture ready for growth

## 🤝 Contributing

We welcome contributions! Whether you're interested in:
- Building the host app
- Creating mini apps
- Improving documentation
- Testing and feedback

Please check our issues and project board for tasks.

## 📄 License

[To be determined]

## 📞 Contact

For questions or collaboration opportunities, please open an issue.

---

**Built for Apple's Mini Apps Partner Program** | **85% Revenue Share** | **iOS & iPadOS**
