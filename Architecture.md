# Family Finance AI Assistant System Architecture Design

## 1. System Overview

### 1.1 Design Goals
- **Lightweight**: Runs locally, no complex server deployment, one-click startup
- **Data Security**: All data stored locally, no external network interfaces exposed
- **Usability**: Desktop application experience, ready to use out of the box
- **Scalability**: Modular design for easy function expansion and upgrades

### 1.2 Product Positioning
- Local desktop financial management tool
- Data completely controlled by user
- Core functions work offline
- AI features optionally connect to network

### 1.3 Technology Selection Principles
- Mature and stable desktop application technology
- Lightweight data storage solution
- Good cross-platform support
- Low resource usage

## 2. Overall Architecture

### 2.1 System Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                    Desktop Application                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    UI Layer                              │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │    │
│  │  │Dashboard │ │Accounting│ │ Reports  │ │AI Assistant│  │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Service Layer                         │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │    │
│  │  │User Svc  │ │AccountSvc│ │ReportSvc │ │ File Svc │   │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    AI Agent Layer                        │    │
│  │  ┌──────────────────────────────────────────────────┐   │    │
│  │  │              Financial Agent                      │   │    │
│  │  │  ┌────────────┐ ┌────────────┐ ┌────────────┐    │   │    │
│  │  │  │ Intent     │ │ Task       │ │ Tool       │    │   │    │
│  │  │  │ Understand │ │ Planning   │ │ Calling    │    │   │    │
│  │  │  └────────────┘ └────────────┘ └────────────┘    │   │    │
│  │  └──────────────────────────────────────────────────┘   │    │
│  │                          │                               │    │
│  │  ┌───────────────────────┴───────────────────────────┐   │    │
│  │  │                    Tools                          │   │    │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────┐ │   │    │
│  │  │  │ Query    │ │ Analysis │ │ Report   │ │ OCR  │ │   │    │
│  │  │  │ Tools    │ │ Tools    │ │ Tools    │ │ Tool │ │   │    │
│  │  │  └──────────┘ └──────────┘ └──────────┘ └──────┘ │   │    │
│  │  └───────────────────────────────────────────────────┘   │    │
│  │                          │                               │    │
│  │  ┌───────────────────────┴───────────────────────────┐   │    │
│  │  │              LLM Provider                          │   │    │
│  │  │  ┌──────────────┐  ┌──────────────┐               │   │    │
│  │  │  │ Cloud API    │  │ Local Model  │               │   │    │
│  │  │  │ (User Config)│  │ (Optional)   │               │   │    │
│  │  │  └──────────────┘  └──────────────┘               │   │    │
│  │  └───────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    Data Layer                            │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │    │
│  │  │   SQLite     │  │ Local Files  │  │ Encryption   │   │    │
│  │  │  Database    │  │ Images/Export│  │   Module     │   │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Application Startup Flow
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  User       │────►│ Password    │────►│ Load        │
│  Starts App │     │ Verify      │     │ Database    │
└─────────────┘     │ (Optional)  │     └─────────────┘
                    └─────────────┘            │
                                               ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  User Uses  │◄────│ Initialize  │◄────│ Initialize  │
│  App        │     │ Services    │     │ UI          │
└─────────────┘     └─────────────┘     └─────────────┘
```

## 3. Technology Stack Selection

### 3.1 Desktop Application Framework
| Technology | Purpose | Description |
|------------|---------|-------------|
| **Tauri 2.0** | Desktop framework | Lightweight, secure, cross-platform (Recommended) |
| or Electron | Desktop framework | Mature, rich ecosystem |
| React / Vue 3 | Frontend framework | Build user interface |
| TypeScript | Development language | Type safety |
| Tailwind CSS | UI styling | Rapid beautiful interface building |

### 3.2 Local Service
| Technology | Purpose | Description |
|------------|---------|-------------|
| Rust (Tauri) | Backend logic | High performance, memory safe |
| or Node.js | Backend logic | JavaScript ecosystem |
| SQLite | Local database | Lightweight, no installation needed |
| sqlcipher | Database encryption | Encrypted data storage |

### 3.3 AI Agent Framework
| Technology | Purpose | Description |
|------------|---------|-------------|
| **LangChain** | Agent framework | Mature ecosystem, rich tools (Recommended) |
| **LangGraph** | Workflow orchestration | Complex task flow control |
| OpenAI API | Large Language Model | User configures API Key |
| Claude API | Large Language Model | Alternative option |
| PaddleOCR | OCR recognition | Runs locally, offline capable |
| LangChain Tools | Tool definition | Custom financial toolset |

#### Agent Framework Comparison
| Feature | LangChain | LangGraph | AutoGen |
|---------|-----------|-----------|---------|
| Learning curve | Medium | Higher | Higher |
| Tool extension | Simple | Simple | Medium |
| Workflow control | Basic | Powerful | Powerful |
| State management | Basic | Complete | Complete |
| Community ecosystem | Rich | Growing | Growing |
| Local deployment | Supported | Supported | Supported |

**Recommended Solution**: LangChain + LangGraph combination
- LangChain handles tool definition and basic Agent capabilities
- LangGraph handles complex financial analysis task flow orchestration

### 3.4 Data Storage
| Technology | Purpose | Description |
|------------|---------|-------------|
| SQLite | Primary database | Business data storage |
| Local filesystem | File storage | Images, export files |
| Encryption module | Data protection | AES-256 encryption |

### 3.5 Technology Comparison

#### Tauri vs Electron
| Feature | Tauri | Electron |
|---------|-------|----------|
| Package size | ~3-10MB | ~50-150MB |
| Memory usage | Low (~50MB) | Higher (~150MB+) |
| Startup speed | Fast | Slower |
| Security | High | Medium |
| Development experience | Good | Excellent |
| Ecosystem maturity | Growing | Mature |

**Recommended Choice**: Tauri 2.0, better fits lightweight positioning

## 4. Module Design

### 4.1 User Service Module (UserService)
```
User Service
├── Application Security
│   ├── Startup password setup/verification
│   ├── Auto-lock feature
│   └── Session timeout management
├── Family Management
│   ├── Create/edit family
│   ├── Add/remove members
│   └── Member permission settings
└── User Preferences
    ├── Language settings
    └── AI service configuration
```

### 4.2 Accounting Service Module (AccountService)
```
Accounting Service
├── Accounting Management
│   ├── Manual entry
│   ├── OCR smart accounting
│   ├── Batch import
│   └── Accounting templates
├── Category Management
│   ├── Default categories
│   ├── Custom categories
│   └── Category icons
├── Account Management
│   ├── Cash account
│   ├── Bank card account
│   └── E-wallet account
└── Budget Management
    ├── Budget setting
    ├── Budget execution tracking
    └── Budget reminders
```

### 4.3 Report Service Module (ReportService)
```
Report Service
├── Statistical Reports
│   ├── Daily report
│   ├── Monthly report
│   ├── Annual report
│   └── Custom period report
├── Data Analysis
│   ├── Income/Expense trends
│   ├── Category statistics
│   ├── Year-over-year/Month-over-month analysis
│   └── Budget execution analysis
└── Data Export
    ├── PDF export
    ├── Excel export
    └── CSV export
```

### 4.4 AI Agent Module (FinancialAgentService)
```
AI Agent Module
├── Agent Core
│   ├── Intent Understanding
│   │   ├── User input parsing
│   │   ├── Intent classification
│   │   └── Entity extraction (amount, date, category, etc.)
│   ├── Task Planning
│   │   ├── Task decomposition
│   │   ├── Execution order planning
│   │   └── Dependency handling
│   └── Tool Calling
│       ├── Tool selection
│       ├── Parameter filling
│       └── Result integration
├── Tools
│   ├── Query Tools
│   │   ├── query_transactions - Query transaction records
│   │   ├── query_balance - Query account balance
│   │   ├── query_budget - Query budget status
│   │   └── query_statistics - Query statistics
│   ├── Analysis Tools
│   │   ├── analyze_spending - Spending analysis
│   │   ├── analyze_trends - Trend analysis
│   │   ├── detect_anomalies - Anomaly detection
│   │   └── health_assessment - Financial health assessment
│   ├── Action Tools
│   │   ├── add_transaction - Add transaction
│   │   ├── update_category - Update category
│   │   └── set_budget - Set budget
│   └── Report Tools
│       ├── generate_report - Generate report
│       ├── export_data - Export data
│       └── ocr_receipt - OCR recognition
├── Memory Management
│   ├── Conversation history storage
│   ├── User preference memory
│   └── Context management
└── Configuration Management
    ├── API Key management
    ├── Model selection
    └── Local model configuration (reserved)
```

#### Agent Workflow Example
```
User Input: "Help me analyze last month's expenses and see where I can save money"

┌─────────────────────────────────────────────────────────────┐
│ Step 1: Intent Understanding                                 │
│   → Intent: Expense analysis + Savings suggestions           │
│   → Entity: Time range = last month                          │
│   → Expectation: Analysis report + Specific suggestions      │
├─────────────────────────────────────────────────────────────┤
│ Step 2: Task Planning                                        │
│   → Task 1: Query last month's expense data                  │
│   → Task 2: Statistics by category                           │
│   → Task 3: Identify abnormal expenses                       │
│   → Task 4: Generate savings suggestions                     │
├─────────────────────────────────────────────────────────────┤
│ Step 3: Tool Calling                                         │
│   → query_transactions(date_range="last_month")              │
│   → analyze_spending(data)                                   │
│   → detect_anomalies(data)                                   │
│   → generate_suggestions(analysis_result)                    │
├─────────────────────────────────────────────────────────────┤
│ Step 4: Result Integration                                   │
│   → Integrate analysis results                               │
│   → Generate natural language response                       │
│   → Return to user                                           │
└─────────────────────────────────────────────────────────────┘
```

### 4.5 File Service Module (FileService)
```
File Service
├── Image Management
│   ├── Screenshot upload
│   ├── Image compression
│   └── Image preview
├── Data Backup
│   ├── Manual backup
│   ├── Auto backup
│   └── Backup encryption
├── Data Recovery
│   ├── Restore from backup
│   └── Data migration
├── Data Import
│   ├── Excel import
│   ├── CSV import
│   └── Other format import
└── Data Export
    ├── Transaction Details Export
    │   ├── File naming: TransactionDetails_YYYYMMDD_HHmmss.xlsx
    │   ├── Content: Data period, export time, transaction records
    │   ├── Fields: Date, category, amount, account, member, remarks
    │   └── Support filtered export
    └── Financial Report Export
        ├── File naming: FinancialReport_YYYYMMDD_HHmmss.xlsx
        ├── Content: Data period, export time, statistical reports
        └── Support monthly/annual/custom period reports
```

#### Excel Export File Format Design
```
Transaction Details Export File Structure:
┌─────────────────────────────────────────────────────────────┐
│ Sheet1: Transaction Details                                 │
├─────────────────────────────────────────────────────────────┤
│ Title: Family Financial Transaction Details                 │
│ Data Period: January 1, 2024 - December 31, 2024            │
│ Export Time: 2024-12-31 15:30:00                            │
│ Family Name: XXX Family                                      │
├─────────────────────────────────────────────────────────────┤
│ Header: Date | Type | Category | Amount | Account | Member | Remarks │
├─────────────────────────────────────────────────────────────┤
│ Data rows...                                                 │
├─────────────────────────────────────────────────────────────┤
│ Summary: Income Total: ¥XX,XXX | Expense Total: ¥XX,XXX | Balance: ¥XX,XXX │
└─────────────────────────────────────────────────────────────┘

Financial Report Export File Structure:
┌─────────────────────────────────────────────────────────────┐
│ Sheet1: Income/Expense Summary                              │
│   - Data period, export time                                 │
│   - Income/Expense totals, balance                           │
│   - Year-over-year/Month-over-month data                     │
├─────────────────────────────────────────────────────────────┤
│ Sheet2: Category Statistics                                 │
│   - Amount and percentage by category                        │
│   - Income category details                                  │
│   - Expense category details                                 │
├─────────────────────────────────────────────────────────────┤
│ Sheet3: Trend Data                                          │
│   - Monthly income/expense trends                            │
│   - Daily average spending data                              │
└─────────────────────────────────────────────────────────────┘
```

## 5. Database Design

### 5.1 Core Data Tables

#### App Config Table (app_config)
| Field | Type | Description |
|-------|------|-------------|
| key | VARCHAR(50) | Config key |
| value | TEXT | Config value |
| updated_at | TIMESTAMP | Updated at |

#### Families Table (families)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| name | VARCHAR(100) | Family name |
| description | TEXT | Description |
| created_at | TIMESTAMP | Created at |
| updated_at | TIMESTAMP | Updated at |

#### Family Members Table (family_members)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID |
| name | VARCHAR(50) | Member name |
| role | VARCHAR(20) | Role (admin/member/viewer) |
| avatar | VARCHAR(255) | Avatar |
| created_at | TIMESTAMP | Created at |

#### Transactions Table (transactions)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID |
| member_id | UUID | Member ID |
| account_id | UUID | Account ID |
| category_id | UUID | Category ID |
| type | TINYINT | Type (1:income, 2:expense) |
| amount | DECIMAL(12,2) | Amount |
| transaction_date | DATE | Transaction date |
| description | TEXT | Description |
| source_type | VARCHAR(20) | Source type (manual/ocr/import) |
| source_image | VARCHAR(255) | Source image path |
| created_at | TIMESTAMP | Created at |
| updated_at | TIMESTAMP | Updated at |

#### Categories Table (categories)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID (null for system default) |
| parent_id | UUID | Parent category ID |
| name | VARCHAR(50) | Category name |
| icon | VARCHAR(50) | Icon |
| type | TINYINT | Type (1:income, 2:expense) |
| sort_order | INT | Sort order |
| is_system | BOOLEAN | Is system category |

#### Accounts Table (accounts)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID |
| member_id | UUID | Member ID |
| name | VARCHAR(50) | Account name |
| type | VARCHAR(20) | Type (cash/bank/wallet) |
| balance | DECIMAL(12,2) | Balance |
| icon | VARCHAR(50) | Icon |
| is_default | BOOLEAN | Is default account |

#### Budgets Table (budgets)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID |
| category_id | UUID | Category ID (null for total budget) |
| amount | DECIMAL(12,2) | Budget amount |
| period | VARCHAR(20) | Period (monthly/yearly) |
| start_date | DATE | Start date |
| end_date | DATE | End date |

#### AI Conversations Table (ai_conversations)
| Field | Type | Description |
|-------|------|-------------|
| id | UUID | Primary key |
| family_id | UUID | Family ID |
| member_id | UUID | Member ID |
| session_id | UUID | Session ID |
| role | VARCHAR(20) | Role (user/assistant) |
| content | TEXT | Content |
| created_at | TIMESTAMP | Created at |

### 5.2 Database File Structure
```
App Data Directory/
├── data/
│   ├── finance.db          # SQLite database file
│   └── finance.db-wal      # WAL log file
├── images/
│   ├── receipts/           # Payment screenshots
│   └── avatars/            # Member avatars
├── backups/
│   ├── backup_20240101.db  # Backup files
│   └── backup_20240115.db
├── exports/
│   ├── report_202401.pdf   # Exported reports
│   └── data_202401.xlsx    # Exported data
└── config/
    ├── app_config.json     # App configuration
    └── ai_config.json      # AI service configuration
```

## 6. Security Design

### 6.1 Data Security
```
┌─────────────────────────────────────────────────────────────┐
│                      Security Architecture                   │
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐     │
│  │ App Password│    │ Database    │    │ File        │     │
│  │ Protection  │    │ Encryption  │    │ Encryption  │     │
│  │             │    │ SQLCipher   │    │ AES-256     │     │
│  └─────────────┘    └─────────────┘    └─────────────┘     │
│         │                  │                  │              │
│         └──────────────────┼──────────────────┘              │
│                            ▼                                 │
│                    ┌─────────────┐                          │
│                    │ Local Key   │                          │
│                    │ Management  │                          │
│                    └─────────────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Security Measures
| Layer | Measure | Description |
|-------|---------|-------------|
| Application | Startup password | Verified at app startup |
| Application | Auto-lock | Auto-lock after inactivity |
| Data | Database encryption | SQLCipher encryption |
| Data | Sensitive field encryption | AES-256 encryption |
| Network | No external interfaces | No network ports exposed |
| Network | Optional connectivity | Only AI features optionally connect |

### 6.3 Key Management
- Master key derived from user password (PBKDF2)
- Database key encrypted and stored by master key
- Sensitive data uses independent key encryption

## 7. Extensibility Design

### 7.1 Plugin Architecture (Reserved)
```
Core Application
├── Core Modules
│   ├── Accounting Core
│   ├── Report Core
│   └── User Management Core
├── Plugin Interfaces
│   ├── Data import plugin interface
│   ├── Report template plugin interface
│   └── AI service plugin interface
└── Extension Modules (Optional)
    ├── More AI services
    ├── More report templates
    └── Third-party data import
```

### 7.2 Version 2.0 Extension Reserved
- Company member data table structure reserved
- Company financial report interface reserved
- Invoice management interface reserved
- Mobile sync interface reserved

### 7.3 Data Migration Support
- Support exporting standard format data
- Support importing from other accounting software
- Support version upgrade data migration

## 8. Deployment Architecture

### 8.1 Application Packaging
```
Windows/
├── FamilyFinanceAI.exe      # Main program
├── resources/
│   └── app.asar             # Application resources
└── data/                    # User data directory

macOS/
├── FamilyFinanceAI.app      # Application bundle
│   ├── Contents/
│   │   ├── MacOS/
│   │   │   └── FamilyFinanceAI
│   │   └── Resources/
│   │       └── app.asar
└── ~/Library/Application Support/FamilyFinanceAI/  # User data
```

### 8.2 Installation Methods
- Windows: Installer (.exe) or portable version (zip)
- macOS: DMG installer or App Store

### 8.3 Update Mechanism
- In-app update check
- Incremental update support
- User manual confirmation for updates

## 9. Performance Optimization

### 9.1 Startup Optimization
- Lazy load non-core modules
- Database connection pool
- Cache frequently used data

### 9.2 Runtime Optimization
- Virtual scrolling (large data lists)
- Pagination loading
- Background tasks don't block UI

### 9.3 Resource Usage Targets
| Metric | Target |
|--------|--------|
| Installation size | < 50MB |
| Cold start time | < 3 seconds |
| Memory usage (idle) | < 100MB |
| Memory usage (active) | < 300MB |
| CPU usage (idle) | < 1% |

## 10. Development Standards

### 10.1 Project Structure
```
FamilyFinanceAI/
├── src/
│   ├── main/                 # Main process (Tauri backend)
│   │   ├── services/         # Business services
│   │   ├── database/         # Database operations
│   │   └── utils/            # Utility functions
│   ├── renderer/             # Renderer process (frontend)
│   │   ├── components/       # UI components
│   │   ├── pages/            # Pages
│   │   ├── stores/           # State management
│   │   └── utils/            # Utility functions
│   └── shared/               # Shared code
├── src-tauri/                # Tauri configuration
├── public/                   # Static assets
├── tests/                    # Test files
└── docs/                     # Documentation
```

### 10.2 Code Standards
- ESLint + Prettier (Frontend)
- Rustfmt + Clippy (Rust backend)
- Git commit standards (Conventional Commits)

### 10.3 Branch Management
- main: Stable release branch
- develop: Development branch
- feature/*: Feature branches
- hotfix/*: Hotfix branches

### 10.4 Release Process
```
Development Complete → Test Verification → Build Package → Version Release → Auto Update Push
```

## 11. Monitoring & Logging

### 11.1 Local Logging
- Application runtime logs
- Error log recording
- User operation logs (optional)

### 11.2 Log Storage
```
App Data Directory/
└── logs/
    ├── app.log              # Application log
    ├── error.log            # Error log
    └── app.log.1            # Log archive
```

### 11.3 Error Handling
- User-friendly error messages
- Automatic error log recording
- One-click export error report

## 12. Future Version Planning

### 12.1 Version 2.0
- Company financial management
- Invoice recognition and management
- Mobile application (LAN sync)

### 12.2 Version 3.0
- Cloud sync (optional)
- Multi-device collaboration
- Family member data sharing
