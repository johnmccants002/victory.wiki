## Sponsorship Feature

### Overview
The sponsorship feature allows users to financially support their friends for certain actions. Users can sponsor a friend for a specified amount for each qualifying post.

### Functionality
- **Sponsoring a Friend:** Users can choose a friend to sponsor and set an amount (e.g., 25 cents) for each qualifying post.
- **Qualifying Posts:** Posts that meet the criteria set by the sponsor (e.g., a workout post).
- **Sponsorship Limits:** Sponsors can set limits, like a maximum amount per day or per post category.

### Data Structure (Firebase)
```json
"sponsorships": {
  "sponsorshipId123": {
    "sponsorUserId": "userId123",
    "recipientUserId": "userId124",
    "amountPerPost": 0.25,
    "category": "workout",
    "dailyLimit": 1.00,
    "active": true
  }
}