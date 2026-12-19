---
title: WebAssembly
status: Completed
category: concept
tags: ["uygulama", "", ""]
---

WebAssembly (genellikle Wasm olarak kısaltılır); C, C++, Rust ve benzeri yüksek seviyeli dillerin derlenmesi için taşınabilir bir hedef olarak tasarlanmış ikili (binary) komut formatıdır. İstemci taraflı (client-side) ve sunucu taraflı (server-side) uygulamaların web üzerinde dağıtılmasını sağlar.
Genellikle web tarayıcılarına entegre edilmiş bir sanal makine içinde çalıştırılabilen düşük seviyeli bir bayt kodu (bytecode) formatıdır. Başlangıçta web için geliştirilmiş olsa da WebAssembly evrensel bir çalışma zamanıdır (universal runtime) ve IoT ile uç (edge) cihazlar gibi web dışı ortamlarda da kullanılır.

## Hangi Sorunları Çözer

Uzun yıllar boyunca LAMP (Linux, Apache, MySQL, PHP) yığını web tabanlı uygulamalar için temel şablondu. Daha sonra JavaScript ön yüz (front-end) uygulama geliştirmenin lideri haline geldi ve Node.js tabanlı uygulamalar standartlaştı. Web etrafındaki teknolojiler geliştikçe, teknolojik ilerlemelere rağmen genellikle derlenen (compiled) dillere kıyasla daha düşük performans gösteren yorumlanan (interpreted) dillere ağırlık verildi.
JavaScript yıllar içinde gelişmiş olsa da yoğun hesaplama gerektiren görevleri çalıştırırken hâlâ performans sınırlarıyla karşılaşmaktadır.
Çalışma zamanında (runtime) derlenen yorumlamalı diller, kod farklı ortamlarda çalıştırıldığında sıklıkla performans ve işlevsellik sorunları yaşar. Buna karşılık derlenmiş ikili dosyalar (compiled binaries), doğru derlendikleri sürece genellikle aynı şekilde çalışır. Ancak tarihsel olarak derlenmiş ikili dosyalar web ortamı için pek uygun olmamıştır.

## Nasıl Yardımcı Olur

WebAssembly, yerel (native) hıza yakın seviyede çalıştırılabilen düşük seviyeli bir ikili format sunarak web uygulamalarının karmaşık hesaplamaları verimli bir şekilde gerçekleştirmesini sağlar.
Geliştiricilerin C, C++, Rust ve diğer dillerdeki mevcut yetkinliklerini kullanarak web uygulamaları geliştirmesine olanak tanır.
Bu durum yeni olanakların önünü açar ve geliştiricilerin mevcut kod tabanlarını ve kütüphaneleri yeniden kullanmasını sağlar.
Ayrıca WebAssembly modülleri farklı tarayıcılar, işletim sistemleri ve cihazlar arasında tutarlı bir şekilde çalışarak platforma özgü kod ihtiyacını azaltır.
Genel olarak WebAssembly; performans kısıtlamalarını, dil sınırlamalarını, kod taşınabilirliğini, güvenlik endişelerini, kod boyutunu ve yükleme süresi sorunlarını ele alarak web uygulaması geliştirme için daha sağlam ve esnek bir ortam sunar.