## ☑️ ERD
![ERD](https://github.com/E-TF/Fresh-place/assets/80368511/1a015bd3-30db-4063-b780-119d1ec864c5)

## ☑️ DDL

회원
```
create table member(
	member_seq bigint primary key auto_increment,
    member_id varchar(100) not null,
    password varchar(255) not null,
    member_name varchar(30) not null,
    phone_number varchar(20) not null,
    email varchar(50) not null,
    member_birth date not null,
    grade_code varchar(20) not null,
    role varchar(20) not null,
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

배송지
```
create table deliver_address(
	deliver_seq bigint primary key auto_increment,
    zip_code varchar(5) not null,
    address varchar(100) not null,
    member_seq bigint not null,
    foreign key(member_seq) references member(member_seq),
    recipient varchar(20) not null,
    contact varchar(20) not null,
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

이미지
```
create table image (
	image_seq bigint primary key auto_increment,
    image_path varchar(200) not null,
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

아이템
```
create table item(
	item_seq bigint primary key auto_increment,
    item_name varchar(100) not null,
    description varchar(500) not null,
    price bigint not null,
    weight bigint not null,
    origin varchar(500),
    inventory bigint not null,
    sales_quantity bigint not null,
    expiration_date timestamp,
    category_code varchar(20) not null,
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

주문
```
create table orders(
	order_seq bigint primary key auto_increment,
    order_name varchar(20) not null,
    order_status_code varchar(20) not null,
    member_seq bigint not null,
    foreign key(member_seq) references member(member_seq),
    zip_code varchar(5) not null,
    address varchar(100) not null,
    receiverName varchar(20) not null,
    receiverPhoneNumber varchar(20) not null,
    placeToReceiveCode varchar(20) not null,
    deliveryStatusCode varchar(10) not null,
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

주문 상세
```
create table order_detail(
	order_detail_seq bigint primary key auto_increment,
    item_count bigint not null,
    total_price bigint not null,
    item_seq bigint not null,
    order_seq bigint not null,
    foreign key(item_seq) references item(item_seq),
    foreign key(order_seq) references orders(order_seq),
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

결제
```
create table payment(
	payment_seq bigint primary key auto_increment,
    payment_amount bigint not null,
    payment_status_code varchar(20) not null,
    payment_method_code varchar(20) not null,
    payment_tid varchar(20) not null,
    order_seq bigint not null,
    foreign key(order_seq) references orders(order_seq),
    created_at timestamp not null default CURRENT_TIMESTAMP,
    updated_at timestamp not null default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```
## ☑️ Use Data
- 코드데이터
- 상품데이터
- 회원데이터
- 주소데이터
- 이미지데이터
- 주문데이터
- 결제데이터
