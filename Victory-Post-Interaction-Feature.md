# Victory Post Interaction Features

## Direct Message Responses to Posts

### Overview
Users can respond to Victory posts through private direct messages (DMs), allowing for personal interactions.

### Functionality
- **Initiating a Direct Message:** Option to send a DM from a Victory post.
- **Privacy:** DMs are private between the sender and the recipient.

### Data Structure (Firebase)
```json
"directMessages": {
  "messageId789": {
    "senderUserId": "userId123",
    "recipientUserId": "userId124",
    "postId": "postId456",
    "timestamp": "2024-01-16T14:00:00Z",
    "messageContent": "Great job on your workout today!"
  }
}
