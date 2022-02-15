# 데이터베이스 구조

## 기본 데이터

- 카테고리
- 레슨
- 유저
- 북마크

## 추가 예정 데이터

- 약관
- 사용자에게 할당된 알람
- 댓글

# ER 다이어그램

## 다이어그램 툴

- 여러 가지 툴이 있지만 마크다운 기반의 mermaid를 사용하였습니다.
    - [https://mermaid-js.github.io/mermaid/#/](https://mermaid-js.github.io/mermaid/#/)
- 선정 이유
    - 마크다운 편집기 혹은 뷰어에서 mermaid를 지원한다면 어디서든 출력 가능합니다.
    - 마크다운 기반 코드이므로 문법이 단순하며 편집 및 수정도 단순합니다.
    - 현재는 노션, typora, gitlab 등이 지원하며 GitHub에선 2022년 초 지원 예정입니다.
        - https://github.blog/2022-02-14-include-diagrams-markdown-files-mermaid/ 엔 2022년 2월 14일자로 지원한다고 합니다.
        - 이 글 작성 시점 (2월 15일)으로 위키엔 다이어그램이 출력되진 않지만 issue에는 출력되는 것을 확인하였습니다. 추후에 wiki 항목에 지원되는지 확인한 후 계속 지원이 되지 않으면 코드 리포지토리 항목에 업로드 하겠습니다.
```mermaid
erDiagram
    CATEGORY ||--|{ LESSON : hasMany
    USER ||--o{ LESSON : hasMany
    USER ||--o{ BOOKMARK : hasMany
    BOOKMARK ||--|{ LESSON : hasOne
    USER ||--o{ COMMENT : hasMany
    LESSON ||--o{ COMMENT : hasMany
    USER ||--o{ LESSON_LIKE : hasMany
    LESSON_LIKE ||--|{ LESSON : hasMany
    CATEGORY {
        integer id
        string name
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    LESSON {
        integer id
        integer tutor_id
        integer catrgory_id
        string title
        integer price
        string location
        number minute_per_lesson
        string content
        string youtube
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    USER {
        integer id
        ENUM type
        string login_id
        string login_password
        string nickname
        string name
        string name_public
        DATE birth
        ENUM gender
        string email
        string phone_number
        bool phone_public
        string image_url
        string introduction
        string youtube
        string instagram
        string soundcloud
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    BOOKMARK {
        integer id
        integer user_id
        integer lesson_id
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    COMMENT {
        integer id
        integer user_id
        integer lesson_id
        string content
        integer stars
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
    LESSON_LIKE {
        integer id
        integer user_id
        integer lesson_id
        DATE createdAt
        DATE updatedAt
        DATE deletedAt
    }
```