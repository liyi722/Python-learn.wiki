### Series类似于一维数组对象，它由一组数据以及一组与之相关的数据标签组成，简单的Series可以按下面的方式进行创建：
obj=pd.Series([4,7,5,3])

obj[1]  #=7

### DataFrame
DataFrame是一个表格型的数据结构，既有行索引又有列索引。行索引称为index，标示每一行数据，列索引称为columns，标示每一列数据。可以简单理解为一个数据表，列索引为数据表中除主键外的一个个字段，行索引相当于数据表中每一条数据的主键值。通过dict来创建DataFrame可以按如下的方式：
data={
'state':['Ohio','Ohio','Ohio','Nevada','Nevada'],
'year':[2001,2001,2002,2001,2002],
'pop':[1.5,1.7,3.6,2.4,2.9]
}
frame=pd.DataFrame(data)
选取某行某列（第二行到第四行的state列）：frame.loc[1:5,'state']

### 读入数据
car=pd.read_csv('车商圈数据探索_V1.0.csv')  #自带表头
没有columns数据，header属性设置为None
card_df=pd.read_csv('card_train.txt',header=None)
card_df.columns = ['id','consume','where','how','time','amount','remainder']

print (car.head(10))





