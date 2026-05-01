# Security Specification for NEP (NSS Emergency Portal)

## 1. Data Invariants
- An Emergency Report must have a valid reporter UID matching the authenticated user.
- User Profiles can only be created/modified by the owner (UID match).
- Volunteers can update emergency statuses, but citizens can only report them.
- Opportunities are read-only for public/volunteers (managed by admins or system).

## 2. The "Dirty Dozen" Payloads (Denial Expected)
1. **Identity Theft**: User A tries to update User B's profile.
2. **Elevated Privileges**: User A tries to set `role: 'authority'` on their own profile during creation.
3. **Ghost Field Injection**: Adding `isVerified: true` to a profile during update.
4. **Spoofed Reporter**: Reporting an emergency with `reporterUid: 'anybody-else'`.
5. **Illegal Status Jump**: A citizen trying to mark a 'pending' emergency as 'resolved'.
6. **Immutable Field Change**: Trying to change `createdAt` on an existing profile.
7. **Resource Poisoning**: Using a 1.5KB string as a profile UID.
8. **PII Leak**: Authenticated user trying to list all user profiles with PII.
9. **Orphaned Report**: Creating an emergency report without a valid reporter link.
10. **Shadow Responder**: A non-volunteer trying to add themselves to the `responders` array.
11. **Timestamp Spoofing**: Sending a manual `createdAt` value instead of server timestamp (if server-supported, or at least validating logic).
12. **Blanket Read Scam**: Requesting all reports without any specific query filters if rules are set to enforce secure list queries.

## 3. Test Runner
*(Conceptual reference - normally here I would describe the test cases for firestore.rules.test.ts)*
