- [การตั้งค่า Keycloak และ Grafana ด้วย OAuth2/OIDC](#การตั้งค่า-keycloak-และ-grafana-ด้วย-oauth2oidc)
  - [ภาพรวมการเชื่อมต่อ](#ภาพรวมการเชื่อมต่อ)
  - [เป้าหมายของการตั้งค่า](#เป้าหมายของการตั้งค่า)
  - [ข้อมูลตัวอย่างที่ใช้ในเอกสาร](#ข้อมูลตัวอย่างที่ใช้ในเอกสาร)
  - [1. การตั้งค่าฝั่ง Keycloak](#1-การตั้งค่าฝั่ง-keycloak)
    - [1.1 สร้าง Realm](#11-สร้าง-realm)
    - [1.2 สร้าง Client สำหรับ Grafana](#12-สร้าง-client-สำหรับ-grafana)
    - [1.3 เปิดใช้งาน PKCE](#13-เปิดใช้งาน-pkce)
    - [1.4 ตั้งค่า Session ของ Realm](#14-ตั้งค่า-session-ของ-realm)
    - [1.5 ตั้งค่า Token ของ Realm](#15-ตั้งค่า-token-ของ-realm)
    - [1.6 เปิดใช้งาน OTP/2FA หลังกรอก Username และ Password](#16-เปิดใช้งาน-otp2fa-หลังกรอก-username-และ-password)
      - [1.6.1 ตั้งค่า OTP Policy](#161-ตั้งค่า-otp-policy)
      - [1.6.2 เปิด Required Action `Configure OTP`](#162-เปิด-required-action-configure-otp)
      - [1.6.3 ตรวจสอบ Browser Authentication Flow](#163-ตรวจสอบ-browser-authentication-flow)
      - [1.6.4 Bind Browser Flow ที่แก้ไขแล้ว](#164-bind-browser-flow-ที่แก้ไขแล้ว)
  - [2. การใช้ Realm Roles เพื่อกำหนดสิทธิ์ใน Grafana](#2-การใช้-realm-roles-เพื่อกำหนดสิทธิ์ใน-grafana)
    - [2.1 สร้าง Realm Roles](#21-สร้าง-realm-roles)
    - [2.2 Assign Realm Roles ให้ผู้ใช้](#22-assign-realm-roles-ให้ผู้ใช้)
    - [2.3 ส่ง Realm Roles ไปใน Token](#23-ส่ง-realm-roles-ไปใน-token)
  - [3. การตั้งค่าฝั่ง Grafana](#3-การตั้งค่าฝั่ง-grafana)
    - [3.1 ตั้งค่า Public URL ของ Grafana](#31-ตั้งค่า-public-url-ของ-grafana)
    - [3.2 ตั้งค่า Session ของ Grafana](#32-ตั้งค่า-session-ของ-grafana)
    - [3.3 ตั้งค่า Generic OAuth/OIDC](#33-ตั้งค่า-generic-oauthoidc)
    - [3.4 ตัวอย่าง Environment Variables สำหรับ Container](#34-ตัวอย่าง-environment-variables-สำหรับ-container)
  - [4. การนำไปใช้งาน](#4-การนำไปใช้งาน)
  - [5. การทดสอบ](#5-การทดสอบ)
    - [5.1 ทดสอบ Login](#51-ทดสอบ-login)
    - [5.2 ทดสอบ Role Mapping](#52-ทดสอบ-role-mapping)
    - [5.3 ทดสอบการบังคับกรอกรหัสผ่านใหม่](#53-ทดสอบการบังคับกรอกรหัสผ่านใหม่)
    - [5.4 ทดสอบ Session Timeout](#54-ทดสอบ-session-timeout)
    - [5.5 ทดสอบ OTP/2FA](#55-ทดสอบ-otp2fa)
  - [6. แนวทางแก้ปัญหาที่พบบ่อย](#6-แนวทางแก้ปัญหาที่พบบ่อย)
    - [พบข้อความ `Invalid parameter: redirect_uri`](#พบข้อความ-invalid-parameter-redirect_uri)
    - [Login แล้ววนกลับมาหน้าเดิม](#login-แล้ววนกลับมาหน้าเดิม)
    - [กรอก Username/Password แล้วไม่เห็นหน้า OTP](#กรอก-usernamepassword-แล้วไม่เห็นหน้า-otp)
    - [พบข้อความ `Missing parameter: code_challenge_method`](#พบข้อความ-missing-parameter-code_challenge_method)
    - [Login ได้แต่สิทธิ์ไม่ถูกต้อง](#login-ได้แต่สิทธิ์ไม่ถูกต้อง)
    - [ผู้ใช้ไม่มี Role แล้วยังเข้า Grafana ได้](#ผู้ใช้ไม่มี-role-แล้วยังเข้า-grafana-ได้)
  - [7. สรุปค่าหลักที่ต้องตรวจสอบ](#7-สรุปค่าหลักที่ต้องตรวจสอบ)

# การตั้งค่า Keycloak และ Grafana ด้วย OAuth2/OIDC

เอกสารนี้อธิบายการเชื่อมต่อ Keycloak กับ Grafana ด้วย Generic OAuth/OIDC ตั้งแต่การสร้าง Client, การใช้ Realm Roles เพื่อกำหนดสิทธิ์ใน Grafana, การตั้งค่า Session/Token และการทดสอบหลังปรับแต่ง

## ภาพรวมการเชื่อมต่อ

```mermaid
sequenceDiagram
    autonumber
    actor User as ผู้ใช้
    participant Grafana as Grafana
    participant Keycloak as Keycloak Realm

    User->>Grafana: เปิด Grafana
    Grafana->>Keycloak: Redirect ไปหน้า Login OIDC<br/>พร้อม client_id, redirect_uri, scope, PKCE และ prompt=login
    Keycloak->>User: แสดงหน้า Login
    User->>Keycloak: กรอก Username/Password
    Keycloak->>User: แสดงหน้า OTP / 2FA Challenge
    User->>Keycloak: กรอกรหัส OTP จาก Authenticator
    Keycloak->>Keycloak: ตรวจสอบ Username/Password และ OTP
    Keycloak->>Grafana: Redirect กลับ /login/generic_oauth<br/>พร้อม Authorization Code
    Grafana->>Keycloak: แลก Authorization Code เป็น Token<br/>ด้วย Client Secret และ PKCE Verifier
    Keycloak-->>Grafana: ส่ง ID Token, Access Token และ Refresh Token
    Grafana->>Keycloak: เรียก UserInfo หรืออ่าน Claims ใน Token
    Keycloak-->>Grafana: ส่งข้อมูลผู้ใช้และ Realm Roles<br/>เช่น realm_access.roles หรือ roles
    Grafana->>Grafana: Mapping Roles เป็น Viewer, Editor, Admin หรือ GrafanaAdmin
    Grafana-->>User: เข้าใช้งาน Grafana ตามสิทธิ์ที่ได้รับ
```

## เป้าหมายของการตั้งค่า

1. ให้ผู้ใช้ Login เข้า Grafana ผ่าน Keycloak
2. ใช้ Realm Roles จาก Keycloak เพื่อกำหนดสิทธิ์ใน Grafana อัตโนมัติ
3. หากไม่มีการใช้งานเกิน 3 ชั่วโมง ให้ Session หมดอายุและบังคับ Logout
4. หากใช้งานต่อเนื่อง ให้ใช้งานได้สูงสุด 1 วัน หรือ 24 ชั่วโมง แล้วบังคับ Logout
5. เมื่อ Session ของ Grafana หมดอายุ ให้ส่งผู้ใช้ไปที่ Keycloak และบังคับให้กรอกรหัสผ่านใหม่เสมอ
6. เปิดใช้งาน PKCE เพื่อเพิ่มความปลอดภัย และแก้ปัญหา `Missing parameter: code_challenge_method`
7. เปิดใช้งาน OTP/2FA ใน Keycloak หลังผู้ใช้กรอก Username และ Password สำเร็จ

## ข้อมูลตัวอย่างที่ใช้ในเอกสาร

ให้แทนค่าตัวอย่างเหล่านี้ให้ตรงกับระบบจริงของคุณ

| ค่า | ตัวอย่าง |
| --- | --- |
| Keycloak URL | `https://keycloak.example.com` |
| Grafana URL | `https://grafana.example.com` |
| Realm | `example-realm` |
| Client ID | `grafana` |
| Client Secret | คัดลอกจากหน้า Credentials ของ Client |

> หมายเหตุ: Keycloak รุ่นใหม่มักใช้ URL รูปแบบ `/realms/<REALM>` ส่วน Keycloak รุ่นเก่าบางระบบอาจยังมี `/auth/realms/<REALM>` ให้เลือกใช้ตาม URL จริงของระบบ

## 1. การตั้งค่าฝั่ง Keycloak

### 1.1 สร้าง Realm

หากมี Realm อยู่แล้วสามารถข้ามขั้นตอนนี้ได้

1. เข้า Keycloak Admin Console
2. ไปที่เมนู Realm ด้านซ้ายบน
3. เลือก Create realm
4. ตั้งชื่อ Realm เช่น `example-realm`
5. กด Create

### 1.2 สร้าง Client สำหรับ Grafana

1. ไปที่เมนู Clients
2. กด Create client
3. กำหนดค่าพื้นฐานดังนี้

| รายการ | ค่าแนะนำ |
| --- | --- |
| Client type | `OpenID Connect` |
| Client ID | `grafana` |
| Name | `Grafana` |
| Client authentication | `ON` |
| Authorization | `OFF` |
| Standard flow | `ON` |
| Direct access grants | `OFF` |
| Service accounts roles | `OFF` |

4. กำหนด URL ของ Grafana

| รายการ | ค่าแนะนำ |
| --- | --- |
| Root URL | `https://grafana.example.com` |
| Home URL | `https://grafana.example.com` |
| Valid redirect URIs | `https://grafana.example.com/login/generic_oauth` |
| Valid post logout redirect URIs | `https://grafana.example.com/*` |
| Web origins | `https://grafana.example.com` |

5. กด Save
6. ไปที่แท็บ Credentials แล้วคัดลอก Client Secret เก็บไว้เพื่อใช้ใน `grafana.ini`

### 1.3 เปิดใช้งาน PKCE

1. ไปที่ Clients แล้วเลือก Client `grafana`
2. เปิดแท็บ Advanced หรือ Advanced settings
3. ในส่วน Advanced OpenID Connect Settings ให้ตั้งค่า

| รายการ | ค่า |
| --- | --- |
| Proof Key for Code Exchange Code Challenge Method | `S256` |

4. กด Save

### 1.4 ตั้งค่า Session ของ Realm

ไปที่ Realm Settings แล้วเปิดแท็บ Sessions จากนั้นกำหนดค่า

| รายการ | ค่าแนะนำ | ความหมาย |
| --- | --- | --- |
| SSO Session Idle | `3 Hours` | ตัด Session เมื่อผู้ใช้ไม่มี Activity |
| SSO Session Max | `1 Day` หรือ `24 Hours` | เวลาสูงสุดของ Session แม้ยังมี Activity |
| SSO Session Idle Remember Me | `3 Hours` | ใช้เมื่อเปิด Remember Me |
| SSO Session Max Remember Me | `1 Day` | ใช้เมื่อเปิด Remember Me |

### 1.5 ตั้งค่า Token ของ Realm

ไปที่ Realm Settings แล้วเปิดแท็บ Tokens จากนั้นกำหนดค่า

| รายการ | ค่าแนะนำ | ความหมาย |
| --- | --- | --- |
| Access Token Lifespan | `5 Minutes` ถึง `15 Minutes` | ลดความเสี่ยงเมื่อ Access Token หลุดรอด |
| Revoke Refresh Token | `ON` | เปิด Token Rotation เพื่อเปลี่ยน Refresh Token หลังใช้งาน |

### 1.6 เปิดใช้งาน OTP/2FA หลังกรอก Username และ Password

หากต้องการให้ Keycloak แสดงหน้ากรอก OTP หลังจากผู้ใช้กรอก Username และ Password สำเร็จ ให้ตรวจสอบ 2 จุดหลักคือ Required Action สำหรับให้ผู้ใช้ลงทะเบียน OTP และ Browser Authentication Flow สำหรับบังคับตรวจ OTP ตอน Login

#### 1.6.1 ตั้งค่า OTP Policy

1. ไปที่เมนู Authentication
2. เปิดแท็บ Policies
3. เลือก OTP Policy
4. กำหนดค่าตามนโยบายขององค์กร เช่น

| รายการ | ค่าแนะนำ |
| --- | --- |
| OTP Type | `Time Based` |
| OTP Hash Algorithm | `SHA1` หรือค่ามาตรฐานขององค์กร |
| Number of Digits | `6` |
| Look Ahead Window | `1` |
| OTP Token Period | `30 Seconds` |

#### 1.6.2 เปิด Required Action `Configure OTP`

Required Action นี้ทำให้ผู้ใช้ต้องลงทะเบียน OTP ด้วยแอป Authenticator เช่น FreeOTP, Google Authenticator, Microsoft Authenticator หรือแอปที่รองรับ TOTP

1. ไปที่เมนู Authentication
2. เปิดแท็บ Required actions
3. หา action ชื่อ `Configure OTP`
4. ตั้งค่า Enabled เป็น `ON`
5. หากต้องการบังคับผู้ใช้ใหม่ทุกคนให้ตั้งค่า OTP ตอน Login ครั้งแรก ให้ตั้ง Default Action เป็น `ON`

สำหรับผู้ใช้เดิมที่มีอยู่แล้ว ให้ assign action นี้เป็นรายคน

1. ไปที่ Users
2. เลือกผู้ใช้ที่ต้องการ
3. เปิดแท็บ Details หรือ Required user actions
4. เพิ่ม Required user action เป็น `Configure OTP`
5. กด Save

อีกวิธีสำหรับผู้ใช้เดิมคือไปที่แท็บ Credentials ของผู้ใช้ แล้วใช้ Credential Reset เพื่อส่งอีเมลให้ผู้ใช้ตั้งค่า OTP ใหม่ โดยเลือก Reset Action เป็น `Configure OTP`

#### 1.6.3 ตรวจสอบ Browser Authentication Flow

ใน Keycloak รุ่นใหม่ Browser flow มักมี sub-flow ชื่อ `Browser - Conditional 2FA` อยู่แล้ว โดยทำงานหลังขั้นตอน Username/Password Form

ให้ตรวจสอบตามนี้

1. ไปที่เมนู Authentication
2. เปิดแท็บ Flows
3. เลือก Flow ที่ Realm ใช้อยู่ เช่น `browser`
4. ตรวจสอบว่ามีขั้นตอน `Username Password Form`
5. ตรวจสอบว่าหลังจากนั้นมี sub-flow `Browser - Conditional 2FA`
6. ภายใน sub-flow ควรมี `OTP Form`
7. หาก `OTP Form` ถูกตั้งเป็น Disabled ให้เปลี่ยนเป็น `Alternative` หรือ `Required` ตามนโยบาย

แนวทางแนะนำสำหรับระบบ Grafana คือ

| กรณี | การตั้งค่าที่แนะนำ |
| --- | --- |
| ต้องการให้ผู้ใช้ที่ตั้ง OTP แล้วถูกถาม OTP ทุกครั้ง | ใช้ `Browser - Conditional 2FA` ตามค่า default และให้ผู้ใช้มี OTP credential |
| ต้องการบังคับผู้ใช้ทุกคนต้องมี OTP | เปิด `Configure OTP` เป็น Default Action และ assign ให้ผู้ใช้เดิมทุกคน |
| ต้องการบังคับ OTP ใน Flow แบบเข้มงวด | Duplicate flow `browser` ก่อน แล้วปรับ `OTP Form` เป็น `Required` ใน flow ที่ copy |

> คำแนะนำ: ควร Duplicate flow เดิมก่อนแก้ไข แล้วค่อย Bind เป็น Browser flow ของ Realm หลังทดสอบสำเร็จ เพื่อหลีกเลี่ยงการแก้ flow หลักผิดจนผู้ใช้ Login ไม่ได้

#### 1.6.4 Bind Browser Flow ที่แก้ไขแล้ว

หากมีการ duplicate และแก้ไข flow ใหม่ ให้ bind flow นั้นกับ Realm

1. ไปที่ Authentication
2. เปิดแท็บ Flows
3. เลือก flow ที่แก้ไขแล้ว
4. กด Action
5. เลือก Bind flow
6. เลือก Browser flow
7. กด Save

หลังจากเปิดใช้งานแล้ว ลำดับการ Login จะเป็น

```text
Username/Password -> Configure OTP หากยังไม่เคยตั้งค่า -> OTP Challenge -> เข้า Grafana
```

## 2. การใช้ Realm Roles เพื่อกำหนดสิทธิ์ใน Grafana

Grafana สามารถรับ Role จาก Token ของ Keycloak แล้วแปลงเป็นสิทธิ์ `Viewer`, `Editor`, `Admin` หรือ `GrafanaAdmin` ได้ผ่านค่า `role_attribute_path`

### 2.1 สร้าง Realm Roles

ไปที่ Realm roles แล้วสร้าง Role ตามตัวอย่างนี้

| Realm Role ใน Keycloak | สิทธิ์ใน Grafana |
| --- | --- |
| `grafana-viewer` | `Viewer` |
| `grafana-editor` | `Editor` |
| `grafana-admin` | `Admin` ของ Organization |
| `grafana-server-admin` | `GrafanaAdmin` ระดับ Server Admin |

> ใช้ `grafana-server-admin` เฉพาะผู้ดูแลระบบที่ต้องมีสิทธิ์ Server Admin จริง ๆ เพราะเป็นสิทธิ์สูงกว่าการเป็น Admin ของ Organization

### 2.2 Assign Realm Roles ให้ผู้ใช้

1. ไปที่ Users
2. เลือกผู้ใช้ที่ต้องการ
3. เปิดแท็บ Role mapping
4. กด Assign role
5. เลือก Filter by realm roles
6. เลือก Role เช่น `grafana-viewer`, `grafana-editor` หรือ `grafana-admin`
7. กด Assign

### 2.3 ส่ง Realm Roles ไปใน Token

โดยปกติ Keycloak มักส่ง Realm Roles ไว้ใน claim `realm_access.roles` อยู่แล้ว หากตรวจ Token แล้วพบ Role ในตำแหน่งนี้ สามารถใช้ `role_attribute_path` แบบอ่านจาก `realm_access.roles` ได้ทันที

หากต้องการให้ Grafana อ่านง่ายขึ้น ให้เพิ่ม Mapper เพื่อส่ง Realm Roles เป็น claim ชื่อ `roles`

1. ไปที่ Client scopes
2. สร้าง Client scope ใหม่ชื่อ `grafana-roles` หรือใช้ Client scope ที่ผูกกับ Client `grafana` อยู่แล้ว
3. ไปที่แท็บ Mappers
4. กด Add mapper แล้วเลือก By configuration
5. เลือก User Realm Role
6. กำหนดค่าดังนี้

| รายการ | ค่าแนะนำ |
| --- | --- |
| Name | `realm roles` |
| Token Claim Name | `roles` |
| Claim JSON Type | `String` |
| Multivalued | `ON` |
| Add to ID token | `ON` |
| Add to access token | `ON` |
| Add to userinfo | `ON` |

7. กลับไปที่ Clients แล้วเลือก Client `grafana`
8. เปิดแท็บ Client scopes
9. เพิ่ม `grafana-roles` เป็น Assigned default client scope

## 3. การตั้งค่าฝั่ง Grafana

เปิดไฟล์ `grafana.ini` ตำแหน่งปกติคือ `/etc/grafana/grafana.ini` หรือกำหนดผ่าน Environment Variables หากใช้งานแบบ Container

### 3.1 ตั้งค่า Public URL ของ Grafana

Grafana ใช้ค่า `[server] root_url` เพื่อสร้าง OAuth callback URL หรือ `redirect_uri` ที่ส่งไปหา Keycloak หากไม่ตั้งค่าส่วนนี้ Grafana อาจใช้ค่า default เป็น `http://localhost:3000/login/generic_oauth` ทำให้ Keycloak ตอบกลับด้วย error `Invalid parameter: redirect_uri`

```ini
[server]
# Domain ที่ผู้ใช้ใช้เปิด Grafana จริง
domain = grafana.example.com

# URL เต็มของ Grafana ที่ผู้ใช้เข้าจาก Browser
root_url = https://grafana.example.com/

# เปิดใช้เฉพาะกรณีวาง Grafana ไว้ใต้ sub-path เช่น https://example.com/grafana/
serve_from_sub_path = false
```

หาก Grafana อยู่หลัง Reverse Proxy, Load Balancer หรือ Ingress ให้ตั้ง `root_url` เป็น URL ภายนอกที่ผู้ใช้เรียกจริง เช่น

```ini
[server]
domain = grafana.example.com
root_url = https://grafana.example.com/
```

หากให้บริการผ่าน sub-path เช่น `https://example.com/grafana/` ให้ตั้งค่าแบบนี้

```ini
[server]
domain = example.com
root_url = https://example.com/grafana/
serve_from_sub_path = true
```

หลังตั้งค่าแล้ว `redirect_uri` ที่ Grafana ส่งไป Keycloak ควรเป็น

```text
https://grafana.example.com/login/generic_oauth
```

และต้องตรงกับค่า `Valid redirect URIs` ใน Keycloak Client

### 3.2 ตั้งค่า Session ของ Grafana

กำหนดเวลา Session ของ Grafana ให้สอดคล้องกับ Keycloak และปิดหน้า Login ด้วย user/password ของ Grafana

```ini
[auth]
# ซ่อนฟอร์ม Login ของ Grafana เพื่อไม่ให้ผู้ใช้ Login ด้วย local user/password
disable_login_form = true

# ตรวจสอบและหมุน Token เบื้องหลังทุก 10 นาที
token_rotation_interval_minutes = 10

# หากไม่มี Activity เกิน 3 ชั่วโมง ให้หลุด Login
login_maximum_inactive_lifetime_duration = 3h

# อายุสูงสุดของ Login Session คือ 24 ชั่วโมง
login_maximum_lifetime_duration = 24h

[auth.basic]
# ปิด Basic Auth ของ Grafana เพื่อบังคับให้ Login ผ่าน Keycloak เท่านั้น
enabled = false

[auth.anonymous]
# ปิด Anonymous Access เพื่อไม่ให้เข้าใช้งานโดยไม่ผ่านการ Login
enabled = false
```

> หมายเหตุ: แม้จะบังคับ Login ผ่าน Keycloak แล้ว Grafana ยังต้องมี user record ภายในระบบสำหรับเก็บโปรไฟล์ สิทธิ์ และ session แต่ผู้ใช้จะไม่ได้ Login ด้วยรหัสผ่านของ Grafana

### 3.3 ตั้งค่า Generic OAuth/OIDC

ตัวอย่างนี้ใช้ Realm Roles จาก claim `realm_access.roles` ซึ่งเป็นรูปแบบที่พบได้บ่อยใน Keycloak

```ini
[auth.generic_oauth]
enabled = true
name = Keycloak
allow_sign_up = true
auto_login = true
client_id = grafana
client_secret = <YOUR_CLIENT_SECRET>
scopes = openid profile email roles

auth_url = https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/auth?prompt=login
token_url = https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/token
api_url = https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/userinfo

use_pkce = true

# เมื่อ Logout จาก Grafana ให้ Logout Session ที่ Keycloak ด้วย แล้ว redirect กลับมาที่ Grafana
# ค่า post_logout_redirect_uri ต้อง URL-encode และต้องอยู่ใน Valid post logout redirect URIs ของ Keycloak Client
signout_redirect_url = https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/logout?client_id=grafana&post_logout_redirect_uri=https%3A%2F%2Fgrafana.example.com%2Flogin

# Mapping Realm Roles จาก Keycloak เป็น Grafana Roles
role_attribute_path = contains(realm_access.roles[*], 'grafana-server-admin') && 'GrafanaAdmin' || contains(realm_access.roles[*], 'grafana-admin') && 'Admin' || contains(realm_access.roles[*], 'grafana-editor') && 'Editor' || contains(realm_access.roles[*], 'grafana-viewer') && 'Viewer' || 'None'
role_attribute_strict = true
allow_assign_grafana_admin = true
skip_org_role_sync = false
```

> หมายเหตุ: ไม่จำเป็นต้องเพิ่ม `oauth_auto_login = true` ในส่วน `[auth]` สำหรับ Grafana รุ่นปัจจุบัน เพราะค่านี้ถูก deprecated แล้ว ให้ใช้ `auto_login = true` ใน `[auth.generic_oauth]` ตามตัวอย่างด้านบนแทน หากเป็น Grafana รุ่นเก่ามากที่ยังไม่รองรับ `auto_login` ราย provider จึงค่อยพิจารณาใช้ `oauth_auto_login`

> หมายเหตุ: `post_logout_redirect_uri` ไม่ใช่ key แยกใน `grafana.ini` แต่เป็น query parameter ที่ใส่ต่อท้าย `signout_redirect_url` ตามตัวอย่างด้านบน

หากสร้าง Mapper ให้ส่ง Realm Roles เป็น claim `roles` ตามหัวข้อ 2.3 ให้เปลี่ยน `role_attribute_path` เป็นแบบนี้แทน

```ini
role_attribute_path = contains(roles[*], 'grafana-server-admin') && 'GrafanaAdmin' || contains(roles[*], 'grafana-admin') && 'Admin' || contains(roles[*], 'grafana-editor') && 'Editor' || contains(roles[*], 'grafana-viewer') && 'Viewer' || 'None'
```

### 3.4 ตัวอย่าง Environment Variables สำหรับ Container

หากใช้งาน Grafana ผ่าน Docker หรือ Kubernetes สามารถกำหนดค่าด้วย Environment Variables ได้ เช่น

```bash
GF_SERVER_DOMAIN=grafana.example.com
GF_SERVER_ROOT_URL=https://grafana.example.com/
GF_SERVER_SERVE_FROM_SUB_PATH=false

GF_AUTH_TOKEN_ROTATION_INTERVAL_MINUTES=10
GF_AUTH_LOGIN_MAXIMUM_INACTIVE_LIFETIME_DURATION=3h
GF_AUTH_LOGIN_MAXIMUM_LIFETIME_DURATION=24h
GF_AUTH_DISABLE_LOGIN_FORM=true
GF_AUTH_BASIC_ENABLED=false
GF_AUTH_ANONYMOUS_ENABLED=false

GF_AUTH_GENERIC_OAUTH_ENABLED=true
GF_AUTH_GENERIC_OAUTH_NAME=Keycloak
GF_AUTH_GENERIC_OAUTH_ALLOW_SIGN_UP=true
GF_AUTH_GENERIC_OAUTH_AUTO_LOGIN=true
GF_AUTH_GENERIC_OAUTH_CLIENT_ID=grafana
GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET=<YOUR_CLIENT_SECRET>
GF_AUTH_GENERIC_OAUTH_SCOPES="openid profile email roles"
GF_AUTH_GENERIC_OAUTH_AUTH_URL="https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/auth?prompt=login"
GF_AUTH_GENERIC_OAUTH_TOKEN_URL="https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/token"
GF_AUTH_GENERIC_OAUTH_API_URL="https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/userinfo"
GF_AUTH_GENERIC_OAUTH_USE_PKCE=true
GF_AUTH_GENERIC_OAUTH_SIGNOUT_REDIRECT_URL="https://<YOUR_KEYCLOAK_URL>/realms/<YOUR_REALM>/protocol/openid-connect/logout?client_id=grafana&post_logout_redirect_uri=https%3A%2F%2Fgrafana.example.com%2Flogin"
GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_PATH="contains(realm_access.roles[*], 'grafana-server-admin') && 'GrafanaAdmin' || contains(realm_access.roles[*], 'grafana-admin') && 'Admin' || contains(realm_access.roles[*], 'grafana-editor') && 'Editor' || contains(realm_access.roles[*], 'grafana-viewer') && 'Viewer' || 'None'"
GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_STRICT=true
GF_AUTH_GENERIC_OAUTH_ALLOW_ASSIGN_GRAFANA_ADMIN=true
GF_AUTH_GENERIC_OAUTH_SKIP_ORG_ROLE_SYNC=false
```

## 4. การนำไปใช้งาน

หลังแก้ไข `grafana.ini` หรือ Environment Variables แล้ว ให้รีสตาร์ท Grafana

```bash
# Linux systemd
sudo systemctl restart grafana-server

# Docker
docker restart <ชื่อ_grafana_container>
```

## 5. การทดสอบ

### 5.1 ทดสอบ Login

1. เปิด Browser แบบ Incognito หรือ Private Window
2. เข้า Grafana
3. กด Login ด้วย Keycloak
4. ตรวจสอบว่าสามารถ Login ได้สำเร็จ
5. ตรวจสอบชื่อผู้ใช้และอีเมลใน Grafana ว่าตรงกับข้อมูลจาก Keycloak

### 5.2 ทดสอบ Role Mapping

1. Assign Realm Role `grafana-viewer` ให้ผู้ใช้ แล้ว Login เข้า Grafana
2. ตรวจสอบว่าผู้ใช้ได้สิทธิ์ Viewer
3. เปลี่ยนเป็น `grafana-editor` แล้ว Login ใหม่
4. ตรวจสอบว่าผู้ใช้ได้สิทธิ์ Editor
5. เปลี่ยนเป็น `grafana-admin` แล้ว Login ใหม่
6. ตรวจสอบว่าผู้ใช้ได้สิทธิ์ Admin ของ Organization

หากใช้ `role_attribute_strict = true` ผู้ใช้ที่ไม่มี Role ตาม Mapping จะถูกปฏิเสธการเข้าใช้งาน Grafana

### 5.3 ทดสอบการบังคับกรอกรหัสผ่านใหม่

1. Login เข้า Grafana ผ่าน Keycloak
2. Logout ออกจาก Grafana
3. Login ใหม่อีกครั้ง
4. Keycloak ควรแสดงหน้ากรอกรหัสผ่าน เพราะกำหนด `prompt=login` ไว้ใน `auth_url`

### 5.4 ทดสอบ Session Timeout

1. Login เข้า Grafana
2. ปล่อย Session ไม่ใช้งานเกิน 3 ชั่วโมง
3. Grafana ควรบังคับให้ Login ใหม่
4. หากใช้งานต่อเนื่องจนครบ 24 ชั่วโมง ระบบควรบังคับให้ Login ใหม่เช่นกัน

### 5.5 ทดสอบ OTP/2FA

1. ใช้ผู้ใช้ที่ยังไม่เคยตั้งค่า OTP แล้วเพิ่ม Required user action เป็น `Configure OTP`
2. Login เข้า Grafana ผ่าน Keycloak
3. หลังกรอก Username และ Password แล้ว Keycloak ควรแสดงหน้าสแกน QR Code เพื่อลงทะเบียน OTP
4. สแกน QR Code ด้วย Authenticator app แล้วกรอกรหัส OTP เพื่อยืนยัน
5. Logout แล้ว Login ใหม่อีกครั้ง
6. หลังกรอก Username และ Password แล้ว Keycloak ควรถามรหัส OTP ก่อน redirect กลับ Grafana

## 6. แนวทางแก้ปัญหาที่พบบ่อย

### พบข้อความ `Invalid parameter: redirect_uri`

หาก Keycloak แสดง error เพราะ Grafana เรียกไปด้วยค่าเช่น `redirect_uri=http%3A%2F%2Flocalhost%3A3000%2Flogin%2Fgeneric_oauth` แปลว่า Grafana ยังสร้าง callback URL จากค่า local/default อยู่

ให้ตรวจสอบตามนี้

- ตั้งค่า `[server] root_url` ให้เป็น URL ภายนอกที่ผู้ใช้เข้าใช้งานจริง เช่น `https://grafana.example.com/`
- ตั้งค่า `[server] domain` ให้ตรงกับ domain ของ Grafana เช่น `grafana.example.com`
- ตรวจสอบ `Valid redirect URIs` ใน Keycloak Client ให้มี `https://grafana.example.com/login/generic_oauth`
- หากใช้ sub-path เช่น `/grafana/` ต้องตั้ง `root_url = https://example.com/grafana/` และ `serve_from_sub_path = true`
- รีสตาร์ท Grafana หลังแก้ `grafana.ini` หรือ Environment Variables

### Login แล้ววนกลับมาหน้าเดิม

- ตรวจสอบ `Valid redirect URIs` ใน Keycloak ต้องตรงกับ `https://<GRAFANA_URL>/login/generic_oauth`
- ตรวจสอบ `root_url` ของ Grafana หากมี Reverse Proxy อยู่ด้านหน้า
- ตรวจสอบว่าเวลาเครื่อง Keycloak และ Grafana ตรงกัน
- หากเปิด `auto_login = true` แล้วต้องการเข้าหน้า Login เพื่อแก้ปัญหาชั่วคราว ให้ลองเข้า `https://<GRAFANA_URL>/login?disableAutoLogin=true`

### กรอก Username/Password แล้วไม่เห็นหน้า OTP

- ตรวจสอบว่า `Configure OTP` ใน Authentication -> Required actions เปิด Enabled เป็น `ON`
- หากเป็นผู้ใช้ใหม่ ให้ตรวจสอบว่า `Configure OTP` ตั้ง Default Action เป็น `ON`
- หากเป็นผู้ใช้เดิม ให้ตรวจสอบว่าผู้ใช้ถูก assign Required user action เป็น `Configure OTP` หรือมี OTP credential อยู่แล้ว
- ตรวจสอบ Browser flow ว่ามี `Browser - Conditional 2FA` หลัง `Username Password Form`
- ตรวจสอบว่า `OTP Form` ใน flow ไม่ได้ถูกตั้งเป็น Disabled
- หากแก้ flow ใหม่ ให้ตรวจสอบว่า bind flow นั้นเป็น Browser flow ของ Realm แล้ว

### พบข้อความ `Missing parameter: code_challenge_method`

- ตรวจสอบว่า Grafana ตั้งค่า `use_pkce = true`
- ตรวจสอบว่า Keycloak Client ตั้งค่า PKCE เป็น `S256`

### Login ได้แต่สิทธิ์ไม่ถูกต้อง

- ตรวจสอบว่าผู้ใช้ถูก Assign Realm Role แล้ว
- Decode Access Token หรือ ID Token แล้วดูว่ามี Role อยู่ใน `realm_access.roles` หรือ `roles`
- ตรวจสอบว่า `role_attribute_path` อ่าน claim ได้ตรงกับ Token จริง
- หากใช้ Mapper เป็น claim `roles` ให้ตรวจสอบว่าเปิด Add to ID token, Add to access token และ Add to userinfo แล้ว

### ผู้ใช้ไม่มี Role แล้วยังเข้า Grafana ได้

- ตั้งค่า `role_attribute_strict = true`
- ตรวจสอบว่าไม่ได้มีค่า `auto_assign_org_role` ที่ให้สิทธิ์เริ่มต้นสูงเกินไป

## 7. สรุปค่าหลักที่ต้องตรวจสอบ

| ส่วน | ค่าที่ต้องตรวจสอบ |
| --- | --- |
| Grafana Server URL | `[server] domain`, `[server] root_url` ตรงกับ URL ภายนอก |
| Keycloak Client | Client authentication `ON`, Standard flow `ON` |
| Redirect URI | `https://<GRAFANA_URL>/login/generic_oauth` |
| PKCE | Keycloak `S256`, Grafana `use_pkce = true` |
| OTP/2FA | เปิด `Configure OTP`, ตรวจ `Browser - Conditional 2FA` และ `OTP Form` |
| Realm Roles | `grafana-viewer`, `grafana-editor`, `grafana-admin`, `grafana-server-admin` |
| Role Mapping | `role_attribute_path` ตรงกับ claim ใน Token |
| Session | Keycloak Idle `3 Hours`, Max `1 Day`; Grafana `3h`, `24h` |
| Force Login | `auth_url` มี `prompt=login` |
