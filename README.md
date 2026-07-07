## Phần 1: Luồng dữ liệu

```text
Client
   │
   │ POST /memberships
   ▼
Nhận Request Body
   │
   ▼
Mở Session (SessionLocal)
   │
   ▼
SELECT customers
WHERE id = customer_id
LIMIT 1
   │
   ├── Không tồn tại
   │      ▼
   │ raise HTTPException(404)
   │
   ▼
SELECT memberships
WHERE card_number = card_number
LIMIT 1
   │
   ├── Đã tồn tại
   │      ▼
   │ raise HTTPException(400)
   │
   ▼
Tạo MembershipModel
   │
   ▼
db.add()
   │
   ▼
db.commit()
   │
   ▼
db.refresh()
   │
   ▼
Trả về 201 Created
   │
   ▼
finally
db.close()
```

---

# Phần 2: Mã nguồn hoàn chỉnh

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel
from sqlalchemy import (
    create_engine,
    Column,
    Integer,
    String,
    ForeignKey
)
from sqlalchemy.orm import declarative_base, sessionmaker

DATABASE_URL = "mysql+pymysql://root:password@localhost:3306/crm_db"

engine = create_engine(DATABASE_URL)

SessionLocal = sessionmaker(
    bind=engine,
    autocommit=False,
    autoflush=False
)

Base = declarative_base()


# ===========================
# Database Models
# ===========================

class CustomerModel(Base):
    __tablename__ = "customers"

    id = Column(Integer, primary_key=True)
    name = Column(String(100))


class MembershipModel(Base):
    __tablename__ = "memberships"

    id = Column(Integer, primary_key=True)
    card_number = Column(String(50), unique=True)
    customer_id = Column(Integer, ForeignKey("customers.id"))


Base.metadata.create_all(bind=engine)


# ===========================
# Request Model
# ===========================

class MembershipCreate(BaseModel):
    card_number: str
    customer_id: int


app = FastAPI()


# ===========================
# API
# ===========================

@app.post("/memberships", status_code=status.HTTP_201_CREATED)
def create_membership(data: MembershipCreate):

    db = SessionLocal()

    try:

        # 1. Kiểm tra khách hàng tồn tại

        customer = (
            db.query(CustomerModel)
            .filter(CustomerModel.id == data.customer_id)
            .first()
        )

        if customer is None:
            raise HTTPException(
                status_code=404,
                detail={
                    "success": False,
                    "status_code": 404,
                    "message": "Khách hàng không tồn tại trên hệ thống",
                    "data": None,
                    "error": "NOT_FOUND",
                    "timestamp": "2026-07-07T00:00:00"
                }
            )

        # 2. Kiểm tra card_number

        card = (
            db.query(MembershipModel)
            .filter(MembershipModel.card_number == data.card_number)
            .first()
        )

        if card is not None:
            raise HTTPException(
                status_code=400,
                detail={
                    "success": False,
                    "status_code": 400,
                    "message": "Mã số thẻ thành viên này đã được sử dụng",
                    "data": None,
                    "error": "BAD_REQUEST",
                    "timestamp": "2026-07-07T00:00:00"
                }
            )

        # 3. INSERT

        membership = MembershipModel(
            card_number=data.card_number,
            customer_id=data.customer_id
        )

        db.add(membership)
        db.commit()
        db.refresh(membership)

        return {
            "success": True,
            "status_code": 201,
            "message": "Tạo thẻ thành viên thành công",
            "data": {
                "id": membership.id,
                "card_number": membership.card_number,
                "customer_id": membership.customer_id
            },
            "error": None,
            "timestamp": "2026-07-07T00:00:00"
        }

    finally:
        db.close()
```

---

# Response thành công (201)

```json
{
    "success": true,
    "status_code": 201,
    "message": "Tạo thẻ thành viên thành công",
    "data": {
        "id": 1,
        "card_number": "VIP0001",
        "customer_id": 5
    },
    "error": null,
    "timestamp": "2026-07-07T00:00:00"
}
```

---

# Customer không tồn tại (404)

```json
{
    "success": false,
    "status_code": 404,
    "message": "Khách hàng không tồn tại trên hệ thống",
    "data": null,
    "error": "NOT_FOUND",
    "timestamp": "2026-07-07T00:00:00"
}
```

---

# Trùng `card_number` (400)

```json
{
    "success": false,
    "status_code": 400,
    "message": "Mã số thẻ thành viên này đã được sử dụng",
    "data": null,
    "error": "BAD_REQUEST",
    "timestamp": "2026-07-07T00:00:00"
}
```

### Ý tưởng chính của bài

1. **Kiểm tra khóa ngoại trước**: dùng `.filter(...).first()` để xác nhận `customer_id` tồn tại, tránh lỗi vi phạm khóa ngoại khi `INSERT`.
2. **Kiểm tra tính duy nhất của `card_number`** trước khi thêm mới để chủ động trả lỗi rõ ràng thay vì để cơ sở dữ liệu phát sinh ngoại lệ.
3. Chỉ khi **cả hai điều kiện đều hợp lệ** mới thực hiện `db.add()`, `db.commit()`, `db.refresh()`, sau đó luôn `db.close()` trong `finally` để giải phóng kết nối.
