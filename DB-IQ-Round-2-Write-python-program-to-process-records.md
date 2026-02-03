#Filter records having error status in each row and add a new keypair processed=true only for rows having status=success

```python
dict_list=[{'delivery' :'parcel1', 'del_date' : '11/2/2025' , 'status' : 'success'},
{'delivery' :'parcel2', 'del_date' : '11/2/2025' , 'status' : 'success'},
{'delivery' :'parcel3', 'del_date' : '11/2/2025' , 'status' : 'error'}]


for dict in dict_list:
    #print(dict.items())
    if(dict['status']!='error'):
        dict['processed']='true'
        
for dict in dict_list:
    print(dict.items())
```