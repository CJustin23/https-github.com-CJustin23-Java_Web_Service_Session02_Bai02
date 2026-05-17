1. Sự khác biệt giữa POST và PUT

    * Post mục đích dùng để tạo mới

    * Put dùng để cập nhật dữ liệu đã tồn tại thường sẽ cập nhật dựa vào id

2. Tính chất idempotent

    * Một http được gọi là idempotent nếu:
        * Gửi một request nhiều lần nhưng vẫn trả về cùng một kết quả

    * POST không idempotent

    * PUT idempotent

3. Tại sao dữ liệu bị trùng lặp

    * API dùng Post cho cả thêm và cập nhật
    * Gây lỗi logic vì đoạn:
        * else {
          customers.add(customer);
          return new ResponseEntity<>(customer, HttpStatus.CREATED);
          }
    * Nếu client gửi Id nhưng:
        * Id ko tồn tại
        * hoặc request bị lặp lại do ấn nhanh
    * Thì hệ thống sẽ lại:
        * Thêm bản ghi mới
        * thay vì báo lỗi

=> dữ liệu trùng lặp, sai nghiệp vụ, không kiểm soát được cập nhật