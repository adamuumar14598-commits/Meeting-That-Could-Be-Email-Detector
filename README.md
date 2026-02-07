# Meeting-That-Could-Be-Email-Detector

## Overview

An AI-powered smart contract system built on Stacks blockchain that analyzes calendar invites and predicts which 60-minute meetings will accomplish what a Slack message could've done. This innovative solution helps organizations optimize their time by identifying meetings that could be more efficiently handled through asynchronous communication.

## Project Description

Meeting-That-Could-Be-Email-Detector is a decentralized application that leverages blockchain technology to provide transparent, immutable meeting efficiency analysis. The system consists of two core smart contracts that work together to evaluate meeting quality and productivity.

### Key Features

- **Buzzword Density Analysis**: Automatically scores meeting agendas by counting corporate buzzwords like 'synergy', 'leverage', 'deep dive', 'touch base', and 'circle back'
- **Decision Tracking**: Binary output system that determines whether a meeting resulted in actionable outcomes or just scheduled another meeting
- **Blockchain-Based Storage**: All meeting analyses are stored immutably on the Stacks blockchain
- **Transparent Scoring**: Public, verifiable meeting efficiency scores
- **Decentralized Decision Making**: No central authority controls the analysis criteria

## Smart Contracts

### 1. buzzword-density-analyzer

This contract analyzes meeting agendas and scores them based on buzzword density. It tracks common corporate jargon and provides a quantitative measure of how much "corporate speak" is present in meeting descriptions.

**Key Functions:**
- Submit meeting agenda for analysis
- Calculate buzzword density score
- Track buzzword occurrences
- Retrieve historical analysis data

### 2. actual-decision-made-boolean

This contract provides a binary assessment of meeting effectiveness by determining whether any actionable decisions were made or if the meeting simply resulted in scheduling another meeting.

**Key Functions:**
- Record meeting outcomes
- Track decision-making patterns
- Provide boolean decision indicators
- Query meeting effectiveness history

## Technology Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Version Control**: Git/GitHub

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm
- Git

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Meeting-That-Could-Be-Email-Detector
```

2. Install dependencies:
```bash
npm install
```

3. Check contract syntax:
```bash
clarinet check
```

### Running Tests

```bash
clarinet test
```

### Deployment

Deploy to Stacks testnet or mainnet using Clarinet's deployment features:

```bash
clarinet deploy
```

## Project Structure

```
Meeting-That-Could-Be-Email-Detector/
├── contracts/
│   ├── buzzword-density-analyzer.clar
│   └── actual-decision-made-boolean.clar
├── tests/
│   ├── buzzword-density-analyzer_test.ts
│   └── actual-decision-made-boolean_test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Use Cases

- **Corporate Teams**: Evaluate meeting efficiency and optimize calendar management
- **Remote Organizations**: Assess whether synchronous meetings are necessary
- **Productivity Consultants**: Provide data-driven insights on meeting culture
- **HR Departments**: Track organizational communication patterns
- **Executive Leadership**: Make informed decisions about meeting policies

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Contact

For questions, issues, or contributions, please open an issue on GitHub or contact the development team.

## Acknowledgments

Built with Clarinet and deployed on the Stacks blockchain. Special thanks to the Stacks and Clarity development community.

---

**Co-Authored-By: Warp <agent@warp.dev>**
