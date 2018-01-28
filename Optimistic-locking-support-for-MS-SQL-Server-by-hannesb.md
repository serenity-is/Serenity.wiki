***************** work in progress ***************

The easiest way to implement optimistic locking or [Optimistic concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control) on a MS SQL Server table is to use a column with data type [ROWVERSION](https://docs.microsoft.com/sql/t-sql/data-types/rowversion-transact-sql).

In this article, I will demonstrate how to add optimistic locking to the Northwind Orders table
# Add a rowversion column to orders table
```cs
using FluentMigrator;

namespace Serene_3_3_15.Migrations.NorthwindDB
{
    [Migration(20180128152500)]
    public class NorthwindDB_20180128_152500_OrderRowVersion : AutoReversingMigration
    {
        public override void Up()
        {
            IfDatabase("SqlServer", "SqlServer2000", "SqlServerCe")
                .Execute.Sql("ALTER TABLE Orders ADD RowVersion rowversion NOT NULL");
        }
    }
}
```
# Add the column to OrderRow.cs
It's important to add the field flag 'Calculated' attribute
```cs
...
    public sealed class OrderRow : Row, IIdRow, INameRow
...
        [DisplayName("Row Version"), NotNull, SetFieldFlags(FieldFlags.Calculated)]
        public byte[] RowVersion
        {
            get { return Fields.RowVersion[this]; }
            set { Fields.RowVersion[this] = value; }
        }
...
        public class RowFields : RowFieldsBase
        {
...
            public ByteArrayField RowVersion;
...
```