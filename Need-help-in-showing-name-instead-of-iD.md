
Using Serenity, I would like to show textual field instead of foreign key in the table but it is not showing. I have the following code:

            [DisplayName("Region"), Column("RegionID"), NotNull, ForeignKey("[dbo].[Region]", "RegionID"), LeftJoin("jRegion"), TextualField("RegionRname")]
            [LookupEditor(typeof(Master.Entities.RegionRow), InplaceAdd = true)]
            public Int16? RegionId { get { return Fields.RegionId[this]; } set { Fields.RegionId[this] = value; } }
            public partial class RowFields { public Int16Field RegionId; }