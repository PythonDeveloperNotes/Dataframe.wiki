### Using dictionary

```python
data = pd.DataFrame({
    'book_id':[123, 124, 125],
    'title':['Python Programming', 'Introduction to Java', 'Mastering Sqlite'],
    'price':[49, 43, 37]
})
```

### Using list

```python
df = pd.DataFrame()
names = ['zhamri', 'Fikri', 'Muqri', 'Zikri']
ages = [31, 16, 11, 7]
df['names'] = names
df['ages'] = ages