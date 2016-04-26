## Creating Objects in the Console

### Creating Collections

> col = Collection.new(title: ['Test Collection'])
> col.depositor='user@example.com'
> col.edit_users=['user@example.com']
> col.save

### Creating Paged Work and Adding to Collection

> work = PagedWork.new(title: ['Test Work'])
> work.depositor='user@example.com'
> work.edit_users=['user@example.com']
> work.creator='user@example.com'
> work.save
> col.members << work

### Creating Container and Adding to Paged Work

> c = Container.new(title: 'Test Container')
> c.save
> work.members << c
> work.save
> col.save

### Creating Pages and Adding to Container

> f1 = FileSet.new(title: ['Page 1'])
> f1.depositor='user@example.com'
> f1.edit_users=['user@example.com']
> f2 = FileSet.new(title: ['Page 2'])
> f2.depositor='user@example.com'
> f2.edit_users=['user@example.com']
> c.members << [f1,f2]
> c.save
> work.save
> col.save
