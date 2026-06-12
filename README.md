namespace rdr2;

internal class Silahlar
{
    public string Ad { get; set; } = string.Empty;
    public double Hasar { get; set; }
    public double Menzil { get; set; }
    public double Mermi { get; set; }
    public double Fiyat { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        var silahListesi = new List<Silahlar>()
        {
            new Silahlar { Ad = "Carbine Repeater", Hasar = 2.4, Menzil = 27, Mermi = 7.0, Fiyat = 90 },
            new Silahlar { Ad = "Lancaster Repeater", Hasar = 2.2, Menzil = 28, Mermi = 12.0, Fiyat = 135 },
            new Silahlar { Ad = "Litchfield Repeater", Hasar = 2.8, Menzil = 28, Mermi = 16, Fiyat = 145 },
            new Silahlar { Ad = "Evans Repeater", Hasar = 2.0, Menzil = 26, Mermi = 26, Fiyat = 140 },
            new Silahlar { Ad = "Varmint Rifle", Hasar = 1.6, Menzil = 28, Mermi = 14, Fiyat = 72 },
            new Silahlar { Ad = "Springfield Rifle", Hasar = 3.2, Menzil = 30, Mermi = 1, Fiyat = 120 },
            new Silahlar { Ad = "Bolt Action Rifle", Hasar = 2.9, Menzil = 27, Mermi = 7, Fiyat = 180 },
            new Silahlar { Ad = "Rolling Block Rifle", Hasar = 3.5, Menzil = 35, Mermi = 1, Fiyat = 187 },
            new Silahlar { Ad = "Rare Rolling Block Rifle", Hasar = 3.5, Menzil = 35, Mermi = 1, Fiyat = 100 },
            new Silahlar { Ad = "Carcano Rifle", Hasar = 3.1, Menzil = 33, Mermi = 6, Fiyat = 190 },
            new Silahlar { Ad = "Elephant Rifle", Hasar = 1000, Menzil = 15, Mermi = 2, Fiyat = 580 },
        };
        Console.Write("0-10 kadar bir sayı giriniz: ");

        var sayi = int.Parse(Console.ReadLine() ?? "");
        if (sayi < silahListesi.Count)
        {
            var secilenSilah = silahListesi[sayi];

            Console.WriteLine($"\nSeçilen Silah: {secilenSilah.Ad}");
            Console.WriteLine(
                $"Hasar: {secilenSilah.Hasar} | Menzil: {secilenSilah.Menzil} | Mermi: {secilenSilah.Mermi} | Fiyat: ${secilenSilah.Fiyat}");

            Console.Write("Rakip adı gir: ");
            var rakipAdi = Console.ReadLine();
            Console.Write("Rakip konumunu gir(x): ");
            var rakipKonumunu1 = double.Parse(Console.ReadLine());
            Console.Write("Rakip konumunu gir(y): ");


            var rakipKonumunu2 = double.Parse(Console.ReadLine());
            var rakipKonumunu = (rakipKonumunu1 * rakipKonumunu1) + (rakipKonumunu2 * rakipKonumunu2);
            var gercekMesafe = Math.Sqrt(rakipKonumunu);
            Console.Write($"\n{gercekMesafe}");
            Console.Write("\nrakibin canı kaç: ");
            var cani = double.Parse(Console.ReadLine());

            Console.Write($"\n hazır mısın?: ");
            var hazirMi = Console.ReadLine();
            var mevcutMermi = secilenSilah.Mermi;
            var a = 1;

            if (String.Compare(hazirMi, "evet", StringComparison.OrdinalIgnoreCase) != 1)
            {
                if (secilenSilah.Menzil >= gercekMesafe)
                {
                    Console.Write("menzil alanında");

                    while (cani >= 0)
                    {
                        cani = cani - secilenSilah.Hasar;
                        mevcutMermi = mevcutMermi - 1;

                        if (mevcutMermi != 0) continue;
                        Console.Write("yeni şarjör takıldı");
                        mevcutMermi = secilenSilah.Mermi;
                        a = a + 1;
                    }

                    var sarjorMaliyet = secilenSilah.Fiyat * a;
                    
                    Console.Write($"\n{sarjorMaliyet}");
                    Console.Write($"\n{rakipAdi}");
                }
                else
                {
                    Console.Write("menzil dışı öldün");
                }
            }
            else
            {
                Console.Write("bir daha dene");
            }
        }
        else
        {
            Console.WriteLine("Geçersiz bir sıra numarası girdiniz! (0-10 arası olmalı)");
        }
    }
}
