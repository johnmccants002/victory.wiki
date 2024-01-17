# Managing Point Allocation for Sponsorships

## Overview

Implementing a system to manage point allocations during sponsorships. This ensures that points are reserved and not overcommitted, maintaining the integrity of sponsorships.

## Data Structure Modifications

### Updated User Points Structure

Incorporates `reservedPoints` to track points committed to sponsorships.

```json
"userPoints": {
  "userId123": {
    "totalPoints": 1500,
    "availablePoints": 1000,
    "reservedPoints": 500
  }
}


```

### Sponsorship Transaction
Points are moved to reservedPoints upon initiating a sponsorship.

```

"sponsorships": {
  "sponsorshipId789": {
    // ...existing fields...
    "pointsOnHold": 500,
    "status": "active" // other statuses: "completed", "voided"
  }
}

```

### Transaction Upon Sponsorship Completion or Voiding
Handles the transfer or return of points based on the sponsorship outcome.

```
"transactions": {
  "transactionId102": {
    "sponsorshipId": "sponsorshipId789",
    "type": "completion", // or "voided"
    "pointsTransferred": 500,
    "timestamp": "2024-01-20T10:00:00Z"
    // ...additional fields...
  }
}


```

## Process Flow

1. **Initiation:** Sponsorship starts, moving points to `reservedPoints`.
2. **During Sponsorship:** Points remain in `reservedPoints`.
3. **Completion/Voiding:**
   - On completion, points are given to the recipient.
   - If voided, points return to the sponsor's `availablePoints`.

## Advantages

- **Prevents Overcommitment:** Ensures users do not pledge more points than available.
- **Transparency:** Clear visibility of available and reserved points.
- **Reliability:** Enhances trust in the sponsorship process.

## Considerations

- **User Interface:** Display available and reserved points clearly.
- **Transaction Monitoring:** Robust tracking of sponsorship status and point movements.
- **Error Handling:** Manage scenarios where available points change during an active sponsorship.

By implementing this structure, the Victory app offers a reliable and transparent system for managing sponsorships, enhancing user trust and satisfaction.



