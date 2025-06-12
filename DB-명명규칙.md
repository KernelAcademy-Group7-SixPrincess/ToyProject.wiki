# 📘 DB 명명 규칙 (Database Naming Convention)

## 1. 테이블 이름 (Table Name)

- **소문자**만 사용
- **스네이크 케이스**(`snake_case`) 사용
- **명사 기반 명명**

---

## 2. 컬럼 이름 (Column Name)

- **소문자 + 스네이크 케이스**
- **boolean 타입**은 `is_`, 'has_' 접두사 사용

---

## 3. 기본 키 & 외래 키 (Primary Key & Foreign Key)

- 기본 키: 항상 `id`
- 외래 키: 참조 테이블 이름 + `_id`

---

---

## 4. 날짜 및 시간 컬럼 (Date / Time Columns)

- `created_at`: 생성 시각
- `updated_at`: 수정 시각

