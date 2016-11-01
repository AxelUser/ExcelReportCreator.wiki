#Usage example

    byte[] file = ExcelReporterFactory.CreateCustomReport<SellsViewModel>("Sells")
    .SetDefHeaderStyle(new CellStyle()
    {
        Border = true,
        CellsColor = System.Drawing.Color.FromArgb(155, 194, 230)
    })
    .SetDefDataCellStyle(new CellStyle()
    {
        Border = true
    })
    .AddColumn(vm => new CustomColumn()
    {
        Name = "Code",
        Value = vm.Id,
        Width = 15
    })
    .AddColumn(vm => new CustomColumn()
    {
        Name = "Shop Adress",
        Value = vm.Adress,
        Width = 50
    })
    .AddColumn(vm => new CustomColumn()
    {
        Name = "Products",
        Value = vm.Products != null ? string.Join("\n\n", vm.Products : null,
        Width = 30
    })
    .AddColumn(vm => new CustomColumn()
    {
        Name = "Date",
        Value = vm.Date,
        Width = 30
    })
    .Create(sellsCollection);