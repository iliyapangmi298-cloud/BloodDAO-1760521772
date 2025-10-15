# BloodDAO - Blockchain Emergency Blood Pool

## Overview

BloodDAO is a revolutionary decentralized autonomous organization (DAO) that manages emergency blood donations and matching through blockchain technology. The system provides a transparent, secure, and efficient platform for blood donors and recipients to connect during critical medical emergencies.

## System Architecture

The BloodDAO system consists of two main smart contracts:

### 1. Blood Registry Contract (`blood-registry.clar`)
- **Donor Management**: Register verified blood donors with medical credentials
- **Blood Inventory**: Track available blood units by type, location, and expiration
- **Donor Verification**: Ensure donors meet medical and safety requirements
- **Blood Type Compatibility**: Automatic matching based on ABO and Rh compatibility
- **Donation History**: Maintain complete records of all donations

### 2. Emergency Requests Contract (`emergency-requests.clar`)
- **Emergency Request Processing**: Handle urgent blood requests from medical facilities
- **Priority System**: Categorize requests by urgency and medical priority
- **Automatic Matching**: Match requests with available donors and blood units
- **Request Fulfillment**: Track the complete lifecycle of emergency requests
- **Medical Facility Verification**: Ensure only authorized facilities can make requests

## Key Features

### 🩸 **Verified Donor Network**
- Comprehensive donor profiles with medical history
- Regular health screening requirements
- Donation frequency tracking and limits
- Donor reward and incentive system

### 🏥 **Medical Institution Integration**
- Verified hospital and clinic registration
- Emergency request prioritization
- Real-time blood availability checking
- Automated matching algorithms

### 🔒 **Security & Privacy**
- HIPAA-compliant data handling
- Encrypted medical information
- Access control for sensitive data
- Audit trail for all transactions

### ⚡ **Emergency Response System**
- 24/7 emergency request processing
- Geolocation-based donor matching
- Automated notification system
- Priority escalation protocols

## Blood Type Compatibility Matrix

| Recipient | Can Receive From |
|-----------|------------------|
| O-        | O-               |
| O+        | O-, O+           |
| A-        | O-, A-           |
| A+        | O-, O+, A-, A+   |
| B-        | O-, B-           |
| B+        | O-, O+, B-, B+   |
| AB-       | O-, A-, B-, AB-  |
| AB+       | All types        |

## Smart Contract Functions

### Blood Registry Contract

#### Public Functions
- `register-donor(donor-info)` - Register a new blood donor
- `update-donor-status(donor, status)` - Update donor verification status
- `add-blood-unit(blood-info)` - Add new blood unit to inventory
- `get-donor-info(donor)` - Retrieve donor information
- `get-available-blood(blood-type, location)` - Check blood availability
- `verify-donor(donor, verifier)` - Medical professional verification

#### Read-Only Functions
- `get-compatible-donors(blood-type, location, amount)` - Find matching donors
- `get-blood-inventory-stats()` - View current inventory levels
- `is-donor-eligible(donor)` - Check donor eligibility
- `get-donation-history(donor)` - View donation records

### Emergency Requests Contract

#### Public Functions
- `create-emergency-request(request-info)` - Submit emergency blood request
- `fulfill-request(request-id, donor, blood-units)` - Fulfill emergency request
- `update-request-status(request-id, status)` - Update request status
- `register-medical-facility(facility-info)` - Register hospital/clinic

#### Read-Only Functions
- `get-active-requests(location)` - View active emergency requests
- `get-request-details(request-id)` - Detailed request information
- `get-priority-requests()` - High-priority emergency requests
- `calculate-match-score(request-id, donor)` - Compatibility scoring

## Data Structures

### Donor Profile
```clarity
{
  id: uint,
  principal: principal,
  blood-type: (string-ascii 3),
  rh-factor: bool,
  location: (string-ascii 100),
  verified: bool,
  last-donation: uint,
  total-donations: uint,
  medical-clearance: bool,
  emergency-contact: (string-ascii 100)
}
```

### Blood Unit
```clarity
{
  id: uint,
  blood-type: (string-ascii 3),
  rh-factor: bool,
  collection-date: uint,
  expiration-date: uint,
  location: (string-ascii 100),
  status: (string-ascii 20),
  donor-id: uint
}
```

### Emergency Request
```clarity
{
  id: uint,
  facility: principal,
  patient-blood-type: (string-ascii 3),
  patient-rh-factor: bool,
  units-needed: uint,
  priority-level: uint,
  location: (string-ascii 100),
  created-at: uint,
  status: (string-ascii 20),
  fulfilled-by: (optional principal)
}
```

## Installation & Setup

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Stacks blockchain development environment

### Quick Start
1. Clone the repository
2. Install dependencies: `npm install`
3. Check contracts: `clarinet check`
4. Run tests: `npm test`
5. Deploy to testnet: `clarinet publish`

### Development Commands
```bash
# Check contract syntax
clarinet check

# Run contract tests
clarinet test

# Deploy to local devnet
clarinet integrate

# Console interaction
clarinet console
```

## Testing

The project includes comprehensive unit tests for all contract functions:

- **Donor Registration Tests**: Verify donor registration and verification flows
- **Blood Inventory Tests**: Test blood unit management and expiration tracking  
- **Emergency Request Tests**: Validate emergency request processing
- **Compatibility Tests**: Ensure blood type matching algorithms work correctly
- **Security Tests**: Verify access controls and data protection

Run tests with: `npm test` or `clarinet test`

## Security Considerations

### Access Control
- Only verified medical facilities can create emergency requests
- Donor information requires appropriate permissions to access
- Admin functions restricted to contract deployer

### Data Integrity
- All medical data is validated before storage
- Blood unit expiration dates are enforced
- Donation frequency limits are automatically checked

### Privacy Protection
- Sensitive medical information is encrypted
- Access logging for audit compliance
- Minimal data exposure principles followed

## Governance

BloodDAO operates as a decentralized autonomous organization with:

- **Community Governance**: Token holders vote on protocol changes
- **Medical Advisory Board**: Licensed professionals guide medical policies
- **Emergency Protocols**: Fast-track decision making for critical situations
- **Transparency Reports**: Regular public reporting on system performance

## Roadmap

### Phase 1 (Current) - Core Platform
- ✅ Basic donor registration and verification
- ✅ Emergency request system
- ✅ Blood type compatibility matching
- ✅ Medical facility integration

### Phase 2 - Enhanced Features
- 🔄 Mobile app integration
- 🔄 Real-time GPS tracking
- 🔄 Automated donor notifications
- 🔄 Advanced analytics dashboard

### Phase 3 - Global Expansion
- 📋 Multi-language support
- 📋 International medical standards compliance
- 📋 Cross-border emergency coordination
- 📋 Integration with national blood banks

## Contributing

We welcome contributions from developers, medical professionals, and community members. Please read our contributing guidelines and submit pull requests for review.

### Development Guidelines
- Follow Clarity best practices
- Include comprehensive tests
- Document all functions and data structures
- Ensure HIPAA compliance for medical data

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

- **Website**: https://blooddao.org
- **Email**: support@blooddao.org  
- **Discord**: https://discord.gg/blooddao
- **Twitter**: @BloodDAO

---

**Emergency Hotline**: For immediate blood emergency assistance, contact your local emergency services (911 in US) and mention BloodDAO for enhanced donor matching.

*Saving lives through blockchain technology* 🩸⛓️