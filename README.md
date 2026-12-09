# PC端连接超时或连接不上的问题及解决方案

## 修改位置1

1.在 `src/common.rs` 文件中，找到 `async fn secure_tcp_impl` 函数，在函数开头添加 `return Ok(());`

2.在 `src/common.rs` 文件中，找到 `async fn key_exchange` 函数，在函数开头添加 `return Ok(true);`

### 修改代码

```rust
async fn secure_tcp_impl(conn: &mut Stream, key: &str, log_on_success: bool) -> ResultType<()> {
    return Ok(());            // ← 直接返回,跳过下面所有逻辑

    if use_ws() { return Ok(()); }
    key_exchange(conn, key, log_on_success).await.map(|_| ())
}

async fn key_exchange(conn: &mut Stream, key: &str, log_on_success: bool) -> ResultType<bool> {
    return Ok(true);          // ← 直接返回,跳过密钥交换

    let rs_pk = get_rs_pk(key);
    ...
    Ok(false)
}
```
