# WellallyHealth

A comprehensive AI-powered personal health management system with 60+ specialized health skills.

## Overview

WellallyHealth is a modular health management platform designed to help individuals track, manage, and understand their health through intelligent conversation and structured data. Built on the Claude AI skills framework, it provides personalized health insights, medication tracking, chronic disease management, and preventive health monitoring.

**Developed by [Wellally](https://www.wellally.tech/)**

## Features

### Core Capabilities

- **AI Health Chat** (`/health-chat`) - Unified conversation entry point that automatically loads and analyzes all your health data
- **User Onboarding** (`/onboarding`) - Guided setup for new users with language selection and profile configuration
- **Health Profile** (`/profile`) - Personal health information management

### Chronic Disease Management

| Skill | Description |
|-------|-------------|
| `/diabetes` | Blood glucose monitoring, HbA1c tracking, TIR analysis, hypoglycemia event logging |
| `/hypertension` | Blood pressure tracking, medication adherence, cardiovascular risk assessment |
| `/copd` | COPD management, symptom tracking, exacerbation prevention |
| `/polypharmacy` | Multi-medication management and safety monitoring |

### Women's Health

| Skill | Description |
|-------|-------------|
| `/cycle` | Menstrual cycle tracking and prediction |
| `/pregnancy` | Pregnancy monitoring and milestone tracking |
| `/postpartum` | Postpartum recovery and wellness |
| `/menopause` | Menopause symptom management and support |

### Men's Health

| Skill | Description |
|-------|-------------|
| `/male-fertility` | Male fertility health tracking |
| `/male-menopause` | Andropause symptom management |
| `/prostate-health` | Prostate health monitoring |

### Children's Health

| Skill | Description |
|-------|-------------|
| `/child-vaccine` | Child vaccination schedule and record management |
| `/child-nutrition` | Pediatric nutrition tracking |
| `/child-sleep` | Children's sleep pattern monitoring |
| `/child-illness` | Common childhood illness guidance |
| `/child-development` | Growth and development milestones |
| `/child-mental` | Children's mental health support |
| `/child-safety` | Child safety guidance |
| `/growth` | WHO growth standards tracking |

### Medication & Safety

| Skill | Description |
|-------|-------------|
| `/medication` | Medication tracking and reminders |
| `/interaction` | Drug-drug and drug-food interaction checker |
| `/allergy` | Allergy record management |
| `/vaccine` | Vaccination record management with schedule tracking |
| `/radiation` | Medical radiation exposure tracking |

### Mental & Cognitive Health

| Skill | Description |
|-------|-------------|
| `/mental-health` | Mental wellness tracking and support |
| `/psych-assess` | Psychological assessment (PHQ-9, GAD-7) |
| `/cognitive` | Cognitive function assessment |
| `/log-feel` | Mood and feeling journal |
| `/sleep` | Sleep quality tracking |

### Preventive Care

| Skill | Description |
|-------|-------------|
| `/screening` | Health screening reminders and records |
| `/nutrition` | Nutritional analysis and recommendations |
| `/diet` | Meal logging and dietary tracking |
| `/fitness` | Exercise and activity logging |
| `/symptom` | Symptom recording and pattern analysis |

### Specialized Health

| Skill | Description |
|-------|-------------|
| `/tcm-constitution` | Traditional Chinese Medicine constitution analysis |
| `/eye-health` | Vision and eye health tracking |
| `/oral-health` | Dental and oral health |
| `/skin-health` | Skin condition monitoring |
| `/sexual-health` | Sexual health management |
| `/occupational-health` | Workplace health and ergonomics |
| `/travel-health` | Travel health preparation and vaccination |

### Health Reports & Consultation

| Skill | Description |
|-------|-------------|
| `/report` | Generate comprehensive health reports |
| `/save-report` | Save and export health reports |
| `/consult` | Medical consultation preparation |
| `/specialist` | Specialist referral guidance |
| `/prepare` | Pre-appointment preparation |
| `/surgery` | Surgical preparation and recovery |
| `/discharge` | Hospital discharge planning |

### Additional Features

| Skill | Description |
|-------|-------------|
| `/goal` | Health goal setting and tracking |
| `/family` | Family health history management |
| `/rehabilitation` | Rehabilitation progress tracking |
| `/puberty` | Puberty education and guidance |
| `/fall` | Fall risk assessment (elderly care) |
| `/language` | Language preference settings |
| `/query-health` | Natural language health queries |

## Project Structure

```
WellallyHealth/
├── skills/                 # 60+ health management skills
│   ├── vaccine/
│   │   ├── SKILL.md        # Skill definition
│   │   ├── schema.json     # Data schema
│   │   └── examples.md     # Usage examples
│   ├── diabetes/
│   ├── health-chat/
│   └── ...
├── data/                   # Health data storage
│   ├── profile.json        # User profile
│   ├── user-settings.json  # User preferences
│   ├── ai-config.json      # AI configuration
│   ├── vaccine-database.json
│   ├── food-database.json
│   └── ...
└── docs/                   # Documentation
```

## Key Features

### Safety-First Design
- Pre-vaccination safety checks (allergies, age appropriateness, drug interactions)
- Drug interaction monitoring
- Medical disclaimers on all health advice
- Emergency medical situation alerts

### Comprehensive Data Management
- Structured JSON schemas for all health data
- Automatic data validation
- Cross-reference between health records
- Local data storage for privacy

### Intelligent Health Analysis
- Trend analysis and pattern recognition
- Risk assessment models
- Personalized recommendations
- Multi-dimensional health insights

### Multi-Language Support
- English and Chinese interface
- Bilingual health content
- Cultural health considerations (TCM)

## Getting Started

1. **Initial Setup**: The system automatically detects new users and starts the onboarding process
2. **Profile Creation**: Set up your basic health information (gender, height, weight, birth date)
3. **Language Selection**: Choose your preferred language
4. **Start Tracking**: Use any skill by typing `/skill-name` followed by your input

### Example Commands

```
/health-chat How has my blood pressure been lately?
/vaccine add Hepatitis B 0-1-6 schedule
/diabetes record fasting 6.5
/medication reminder
/report generate monthly summary
```

## Data Privacy

- All health data is stored locally on your device
- No cloud sync or external data transmission
- User has full control over data export and deletion
- Privacy-first design philosophy

## Technical Stack

- **Framework**: Claude AI Skills System
- **Data Format**: JSON with comprehensive schemas
- **Language Support**: English, Chinese
- **Integration**: Claude Code CLI

## Contributing

This project is developed by the [Wellally](https://www.wellally.tech/) team.

## License

Copyright (c) Wellally. All rights reserved.

## Disclaimer

This health management system is for informational and educational purposes only. It is not intended to replace professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.

**Emergency Warning**: If you are experiencing a medical emergency, please call emergency services immediately.

---

**[Wellally](https://www.wellally.tech/)** - Your AI-Powered Health Companion
