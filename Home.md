*Implement a image dump for 2d arrays*
```
void drawMap(int[,] map, List<(int x, int y)> lowPoints = null)
{
	var mx = map.GetLength(1);
	var my = map.GetLength(0);
	var image = new System.Drawing.Bitmap(mx * 10, my * 10);
	var blues = Enumerable.Range(0, 10).Select(n => new SolidBrush(Color.FromArgb(60, 60, 100 + n * 10))).ToArray();
	var reds = Enumerable.Range(0, 10).Select(n => new SolidBrush(Color.FromArgb(100 + n * 10, 30, 10))).ToArray();
	var colors = blues.Concat(reds).Concat(new[] { (SolidBrush)Brushes.White }).ToArray();
	using (var graphics = System.Drawing.Graphics.FromImage(image))
	{
		graphics.Clear(System.Drawing.Color.PowderBlue);

		for (var x = 0; x < mx; x++)
		{
			for (var y = 0; y < my; y++)
			{
				graphics.FillRectangle(colors[map[y, x] % colors.Length], new Rectangle(x * 10, y * 10, 10, 10));
			}
		}

		if (lowPoints != null)
		{
			foreach (var lp in lowPoints)
			{
				graphics.FillRectangle(Brushes.Bisque, new Rectangle((lp.x * 10) + 3, (lp.y * 10) + 3, 6, 6));
			}
		}
	}

	image.Dump();
}
```