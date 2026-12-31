---
slug: currency-switcher-v2.2.0-release
title: "Currency Switcher 2.2.0 — Os endereços IP dos visitantes não saem mais do seu servidor"
authors: [maxhandmade]
tags: [release, currency-switcher, privacy, geolocation]
date: 2026-09-07T13:25
---

A versão 2.2.0 é uma correção de privacidade. Em uma loja sem um banco de dados local da MaxMind, a geolocalização podia enviar o endereço IP de cada novo visitante para um serviço remoto de geolocalização. Isso não pode mais acontecer. A geolocalização também passa a vir desativada por padrão em novas instalações. Se você depende dela, leia a última seção: em algumas lojas, agora é preciso ajustar uma configuração para que ela continue funcionando.

{/* truncate */}

## O que mudou

Para detectar a moeda de um visitante, o plugin pergunta ao WooCommerce em qual país o visitante está. Quando o WooCommerce não tinha um banco de dados local da MaxMind, essa consulta podia recorrer a um serviço remoto de geolocalização, que recebia o endereço IP do visitante. O próprio código da loja do WooCommerce desativa esse recurso alternativo; este plugin chamava a mesma função com os valores padrão, então, para este recurso, a alternativa continuava ativa. A versão 2.2.0 também a desativa. A detecção agora usa apenas o cabeçalho de país da CloudFlare ou um banco de dados da MaxMind no seu próprio servidor — **nenhum dado do visitante sai do seu servidor**.

## A geolocalização começa desativada em novas instalações

Descobrir o país de um visitante a partir do endereço IP dele é um tratamento de dados, por isso, em uma nova instalação, agora é algo que você ativa de forma deliberada, na aba **Avançado**. **As lojas que forem atualizadas mantêm a configuração que já tinham** — nada é desativado automaticamente.

## ⚠️ Se você usa a geolocalização sem CloudFlare ou MaxMind

A detecção agora não encontrará nada em vez de consultar um serviço remoto, e os visitantes permanecerão na sua moeda base até escolherem uma. Para manter o recurso, adicione uma chave de licença gratuita do MaxMind GeoLite2 em **WooCommerce > Configurações > Integração > Geolocalização MaxMind**. O WooCommerce então baixa o banco de dados e o mantém atualizado, e todas as consultas acontecem no seu próprio servidor. A aba Avançado agora informa o que a geolocalização exige, esteja ela ativada ou não. Detalhes: [Configurações avançadas](/docs/advanced-settings) e [Detecção de moeda](/docs/currency-detection).

[2.2.0 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.0)
