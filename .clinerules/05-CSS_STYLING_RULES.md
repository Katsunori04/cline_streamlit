# CSS_STYLING_RULES.md

## 原則

- st.container(key=...)
- .st-key-<key>
- st.markdown + unsafe_allow_html=True

## 例

```python
# Reason: KPIカードを局所的に装飾
st.markdown("""
<style>
.st-key-kpi_card {
  padding: 12px;
  border-radius: 10px;
}
</style>
""", unsafe_allow_html=True)

with st.container(key="kpi_card"):
    st.metric("PI", 123)
```
