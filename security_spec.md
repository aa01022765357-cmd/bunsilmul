# Firestore Security Specification

## 1. Data Invariants
- `/lostItems/{itemId}` 문서는 반드시 인증 및 이메일 검증이 완료된 사용자(`request.auth != null && request.auth.token.email_verified == true`)만 생성·조회·수정·삭제할 수 있습니다.
- 모든 문서는 `ownerId`가 요청자의 `request.auth.uid`와 정확히 일치해야 하며, 생성 후 `ownerId` 및 `createdAt`은 변경할 수 없습니다.
- 신규 생성 시 `status`는 반드시 `'보관중'`이어야 하며, 상태 전환은 `'보관중'` → `'반환 완료'` 단방향으로만 허용됩니다(종료 상태 잠금).
- 모든 문자열 필드는 `firebase-blueprint.json`에 정의된 `minLength` / `maxLength` 경계를 엄격히 준수합니다.

## 2. The "Dirty Dozen" Payloads (Rejected with PERMISSION_DENIED)
1. **Unauthenticated Create**: `auth == null` 상태로 문서 생성 시도.
2. **Unverified Email Create**: `email_verified == false` 상태에서 생성 시도.
3. **Identity Spoofing**: `ownerId`에 타인의 UID를 넣어 생성 시도.
4. **Initial Status Bypass**: 생성 시 `status: '반환 완료'`로 초기 상태 우회 시도.
5. **Shadow Field Injection (Ghost Field)**: 생성 시 `isAdmin: true` 등 미정의 필드 추가.
6. **Client Timestamp Forgery**: `createdAt`에 `request.time`이 아닌 임의의 과거/미래 시각 입력.
7. **Empty String Poisoning**: `itemName: ""` (길이 0) 입력.
8. **Resource Exhaustion (1MB String)**: `foundLocation`에 120자를 초과하는 초대형 문자열 입력.
9. **ID Poisoning**: 문서 ID(`itemId`)에 공백·슬래시·128자 초과 문자열 사용.
10. **Unauthorized Cross-User List/Get**: 타인의 `ownerId` 문서를 조회하거나 전체 목록을 `where('ownerId', '==', uid)` 없이 조회.
11. **Terminal State Reversion**: 이미 `'반환 완료'` 상태인 문서의 `status`를 다시 `'보관중'`으로 되돌리는 업데이트.
12. **Immutable Field Mutation**: 업데이트 시 `itemName`, `ownerId`, 또는 `createdAt` 변조 시도.
