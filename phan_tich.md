


Nguyên Nhân JWT không hợp lệ nằm ở đoạn mã sau:


```java
// Tạo key để ký JWT
Key key = key.SecretKeyFor(SignatureAlgorithm.HS256);


// Tạo MỘT key khác để xác thực
Key differentKey = keys.Keys.secretKeyFor(SignatureAlgorithm.HS256);

```

Tại sao lỗi ?
- JWT được tạo bằng thuật toán HS256 (HMAC SHA-256) là thuật toán đối xứng(symmetric algorithm)
- Khi ký(sign) Token -> Dùng Secret Key
- Khi xác thực (Verify) Token -> Phải dùng đúng Secret Key đã dùng để ký

Quy Trình:

1. Hệ thốn tạo JWT
```java
.signWith(key, SignatureAlgorithm.HS256);
```

=> Chữ ký (signature) được tạo dựa trên dữ liệu JWT + key.

2. Khi xác thực
```java
.setSigningKey(differentKey)
.parseClaimsJws(jwtToken);
```

=> JWT dùng diferentKey để tính lại chữ ký


3. vì

```java

differentKey != key

```

=> chữ ký lại không khớp với chữ ký Trong JWT


=> Invalid JWT hoặc lỗi Tương tự


Kết luận

JWT phải được:

* Ký bằng một Secret Key.
* Xác thực bằng chính Secret Key đó.
