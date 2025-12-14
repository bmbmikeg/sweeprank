# SweepRank Project Documentation for AI Agents

## Project Overview

SweepRank is a comprehensive sweepstakes casino platform that provides rankings, bonus tracking, complaint resolution, and a unique game catalog system. The platform helps users discover and track sweepstakes casinos while maintaining detailed information about games, bonuses, and casino performance.

**Last Updated:** 2025-12-14

---

## Core Features

### 1. Casino Rankings System

The casino ranking system evaluates and ranks sweepstakes casinos based on multiple criteria:

- **Rating Algorithm**: Multi-factor scoring system including:
  - Game variety and quality
  - Bonus offerings and redemption rates
  - Customer support responsiveness
  - Payment processing speed
  - User reviews and feedback
  - Complaint resolution metrics
  - Platform stability and uptime

- **Filtering & Sorting**: 
  - Sort by rating, bonus value, game count, or user popularity
  - Filter by features (e.g., crypto payments, mobile app, instant play)
  - State/region availability filtering

- **Casino Profiles**: Each casino has a detailed profile including:
  - Overview and key features
  - Available games and providers
  - Current bonuses and promotions
  - Payment methods and redemption options
  - User reviews and ratings
  - Complaint history and resolution status

### 2. Bonus Tracking with Auto-Collect

A sophisticated bonus management system that helps users maximize their rewards:

- **Bonus Discovery**:
  - Aggregates bonuses from all tracked casinos
  - Categorizes bonuses (welcome, no deposit, reload, daily, VIP)
  - Tracks expiration dates and terms
  - Shows wagering requirements and redemption conditions

- **Auto-Collect Feature**:
  - Automated bonus claim detection
  - Integration with casino APIs where available
  - Notification system for new bonuses
  - Tracks claimed vs. available bonuses per user
  - Bonus value calculator considering wagering requirements

- **Bonus History**:
  - User's claimed bonus history
  - Success rates and redemption tracking
  - Value analysis (actual value vs. advertised value)
  - Comparative bonus performance across casinos

- **Smart Recommendations**:
  - Personalized bonus suggestions based on user preferences
  - Best value calculations
  - Timing optimization for claiming bonuses

### 3. Complaint Resolution System

A transparent system for handling and tracking user complaints:

- **Complaint Submission**:
  - Structured complaint forms with categories:
    - Payment/Redemption issues
    - Bonus disputes
    - Game fairness concerns
    - Account access problems
    - Customer service issues
  - Evidence upload (screenshots, communication logs)
  - Severity rating system

- **Resolution Tracking**:
  - Status tracking (Submitted → Under Review → In Progress → Resolved/Unresolved)
  - Timeline tracking for response times
  - Communication thread between user, SweepRank, and casino
  - Escalation procedures for unresolved issues

- **Impact on Rankings**:
  - Complaint frequency affects casino ratings
  - Resolution speed and quality factored into scores
  - Public complaint history visible on casino profiles
  - Trend analysis for recurring issues

- **Mediation Service**:
  - SweepRank acts as mediator between users and casinos
  - Documentation of resolution attempts
  - Success rate tracking per casino
  - Industry best practices recommendations

### 4. Game Catalog Feature (Unique Feature)

The most comprehensive database of sweepstakes casino games:

- **Universal Game Database**:
  - Tracks every game from every provider in the sweepstakes space
  - Comprehensive game metadata:
    - Game name, provider, and type (slots, table games, live dealer, etc.)
    - RTP (Return to Player) percentages where available
    - Volatility ratings
    - Theme and features
    - Release date and update history
    - Visual assets (thumbnails, screenshots, videos)

- **Casino Availability Tracking**:
  - Shows which casinos offer each specific game
  - Real-time availability status
  - Regional restrictions tracking
  - Mobile vs. desktop availability
  - Demo mode availability

- **Betting Limits Database**:
  - Minimum and maximum bet limits per game per casino
  - Currency/coin denomination tracking
  - VIP/high roller limit information
  - Historical limit changes
  - Comparison tools across casinos for the same game

- **Game Search & Discovery**:
  - Advanced search by provider, type, RTP, volatility, theme
  - "Where to play" functionality for specific games
  - Best limits finder (find casinos with best min/max for your budget)
  - Similar games recommendations
  - New game alerts by provider or genre

- **Provider Intelligence**:
  - Complete provider catalog
  - Provider game portfolios
  - Casino partnerships by provider
  - Provider reputation and reliability ratings
  - New release tracking by provider

- **Analytics & Insights**:
  - Game popularity rankings
  - Most widely available games
  - Bet limit trends across the industry
  - Provider market share analysis
  - Gap analysis (games not available at specific casinos)

---

## Technical Architecture

### Technology Stack

- **Frontend**: [Specify framework - React, Vue, Next.js, etc.]
- **Backend**: [Specify - Node.js, Python, etc.]
- **Database**: [Specify - PostgreSQL, MongoDB, etc.]
- **API Layer**: RESTful API / GraphQL
- **Authentication**: JWT / OAuth
- **Caching**: Redis for performance
- **Job Queue**: For automated bonus tracking and data updates

### Key Data Models

#### Casino Model
```javascript
{
  id: string,
  name: string,
  slug: string,
  rating: number,
  features: array,
  bonuses: array,
  games: array,
  complaints: array,
  paymentMethods: array,
  supportChannels: array,
  licenses: array,
  availability: object
}
```

#### Game Model
```javascript
{
  id: string,
  name: string,
  provider: object,
  type: string,
  rtp: number,
  volatility: string,
  theme: array,
  availability: [{
    casinoId: string,
    minBet: number,
    maxBet: number,
    currency: string,
    isActive: boolean,
    platforms: array
  }],
  metadata: object
}
```

#### Bonus Model
```javascript
{
  id: string,
  casinoId: string,
  type: string,
  value: number,
  currency: string,
  wagerRequirement: number,
  expirationDate: date,
  terms: string,
  autoCollectible: boolean,
  claimUrl: string,
  status: string
}
```

#### Complaint Model
```javascript
{
  id: string,
  userId: string,
  casinoId: string,
  category: string,
  severity: string,
  description: string,
  evidence: array,
  status: string,
  timeline: array,
  resolution: object,
  publicVisible: boolean
}
```

---

## Development Guidelines

### Code Style & Standards

- Follow ESLint/Prettier configurations
- Use TypeScript for type safety
- Write descriptive commit messages following conventional commits
- Maintain comprehensive test coverage (unit, integration, e2e)
- Document all API endpoints with OpenAPI/Swagger

### Best Practices

1. **Data Accuracy**: All casino, game, and bonus data must be verified
2. **Real-time Updates**: Implement webhooks and scheduled jobs for data freshness
3. **User Privacy**: Handle user data according to GDPR/CCPA
4. **Performance**: Optimize queries, implement caching, use CDN for assets
5. **Accessibility**: Ensure WCAG 2.1 AA compliance
6. **Mobile-First**: Responsive design for all features
7. **SEO**: Optimize for search engines with proper meta tags and structured data

### Testing Requirements

- Unit tests for all business logic
- Integration tests for API endpoints
- E2E tests for critical user flows:
  - Casino discovery and ranking
  - Bonus claiming process
  - Complaint submission and tracking
  - Game search and filtering
- Performance testing for database queries
- Security testing for authentication and authorization

---

## API Integration Patterns

### Casino API Integration
- Implement standardized adapters for different casino APIs
- Handle rate limiting and API quotas
- Fallback to web scraping when APIs unavailable
- Data validation and normalization

### Game Provider Integration
- Direct provider API integration where possible
- Regular data synchronization schedules
- Version control for game metadata changes
- Handle provider-specific data formats

### Bonus Auto-Collect System
- Authenticated API calls to claim bonuses
- Headless browser automation as fallback
- Queue-based processing for scalability
- Error handling and retry logic
- User notification system

---

## Feature-Specific Implementation Notes

### Casino Rankings Algorithm
```javascript
calculateRanking(casino) {
  const weights = {
    gameVariety: 0.20,
    bonusValue: 0.15,
    payoutSpeed: 0.20,
    customerSupport: 0.15,
    userReviews: 0.15,
    complaintResolution: 0.15
  };
  
  // Weighted average with recent performance emphasis
  return weightedScore(casino, weights);
}
```

### Bonus Value Calculator
Consider playthrough requirements, game contributions, time limits, and max cashout caps to calculate real bonus value.

### Game Availability Checker
Implement polling system to verify game availability across casinos, with smart scheduling to minimize API calls.

### Complaint Resolution SLA
- Initial response: 24 hours
- Casino contact: 48 hours
- Resolution target: 7-14 days depending on complexity

---

## Security Considerations

- Input validation and sanitization for all user inputs
- SQL injection prevention with parameterized queries
- XSS protection with content security policy
- CSRF protection for state-changing operations
- Rate limiting on API endpoints
- Secure credential storage for casino integrations
- Regular security audits and penetration testing

---

## Deployment & Operations

### Environments
- **Development**: Local development with mock data
- **Staging**: Pre-production testing environment
- **Production**: Live platform with full monitoring

### Monitoring & Alerts
- Application performance monitoring (APM)
- Error tracking and logging
- Uptime monitoring for critical services
- Data accuracy alerts for casino/game information
- User activity analytics

### Backup & Recovery
- Automated daily database backups
- Point-in-time recovery capability
- Disaster recovery plan with RTO/RPO objectives

---

## Future Enhancements

- **AI-Powered Recommendations**: Machine learning for personalized casino and bonus recommendations
- **Live Game Tracking**: Real-time game session tracking and statistics
- **Community Features**: User forums, game reviews, and strategy sharing
- **Mobile Apps**: Native iOS and Android applications
- **Affiliate Program**: Revenue sharing for casino referrals
- **VIP Program**: Enhanced features for premium users
- **Crypto Integration**: Cryptocurrency payment and redemption tracking
- **Social Features**: Friend connections, achievements, and leaderboards

---

## Contributing

When contributing to SweepRank, please:

1. Review this documentation thoroughly
2. Check existing issues and PRs to avoid duplicates
3. Follow the established code style and patterns
4. Write tests for new features
5. Update documentation for API or feature changes
6. Ensure all tests pass before submitting PR
7. Provide clear PR descriptions with context and screenshots

---

## Resources & References

- **Project Repository**: https://github.com/bmbmikeg/sweeprank
- **API Documentation**: [Link to API docs]
- **Design System**: [Link to design system/Figma]
- **Issue Tracker**: GitHub Issues
- **Team Communication**: [Slack/Discord/etc.]

---

## Contact & Support

For questions about this project:
- **Maintainer**: @bmbmikeg
- **Project Issues**: https://github.com/bmbmikeg/sweeprank/issues

---

*This documentation is maintained for AI agents (GitHub Copilot, Claude, ChatGPT, etc.) to understand the project context and provide accurate code suggestions and assistance.*
