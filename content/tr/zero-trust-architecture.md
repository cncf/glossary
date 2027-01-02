---
title: Sıfır Güven Mimarisi
status: Completed
category: concept
tags: ["güvenlik", "", ""]
---

Sıfır güven mimarisi (Zero Trust Architecture), güven kavramının tamamen ortadan kaldırıldığı bir BT sistemi tasarım ve uygulama yaklaşımını ifade eder.
Temel ilkesi "asla güvenme, her zaman doğrula" olan bu yaklaşımda cihazlar ve sistemler, sistemdeki diğer bileşenlerle iletişim kurmadan önce her seferinde kimliklerini doğrulamak zorundadır.
Günümüzde pek çok kurumsal ağda, ağ sınırları içindeki sistemler ve cihazlar "güvenilir" kabul edilen çevre (perimeter) içinde yer aldıkları için birbirleriyle serbestçe iletişim kurabilirler.
Sıfır güven mimarisi ise bunun tam tersi bir yaklaşım benimser: Sistem bileşenleri kurumsal ağ sınırlarının içinde yer alsalar bile herhangi bir iletişim kurmadan önce doğrulamadan geçmek zorundadır.

## Hangi Sorunları Çözer

Kurumsal ağ sınırı içindeki sistem ve cihazlara varsayılan olarak güvenilen geleneksel yaklaşımda, güven bulunduğu sürece sorun olmayacağı varsayılır.
Sıfır güven mimarisi ise güvenin kendisinin bir güvenlik açığı olduğunu kabul eder.
Bir saldırgan güvenilir bir cihaza erişim sağladığında, o cihaza tanınan güven ve yetki düzeyine bağlı olarak tüm sistem saldırıya açık hale gelir; çünkü saldırgan artık "güvenilir" ağ sınırı içindedir ve sistem genelinde yatay hareket (lateral movement) gerçekleştirebilir.
Sıfır güven mimarisinde varsayılan güven ortadan kaldırıldığı için saldırgan sistem içinde ilerleyebilmek adına her adımda doğrulamadan geçmek zorunda kalır ve böylece saldırı yüzeyi daraltılmış olur.

## Nasıl Yardımcı Olur

Sıfır güven mimarisini benimsemenin başlıca faydası, saldırı yüzeyinin küçülmesiyle birlikte güvenliğin önemli ölçüde artmasıdır.
Kurumsal sistemden varsayılan güveni kaldırmak, bir saldırganın sistemin diğer alanlarına erişebilmek için aşması gereken güvenlik kapılarının sayısını ve gücünü artırır.
