# Bar Boss — Gestão de bares

Aplicativo mobile em Flutter para proprietários de bares organizarem estabelecimentos, eventos, atrações e promoções.

## Visão geral

O Bar Boss centraliza a agenda e a operação de eventos de um estabelecimento em uma experiência mobile. O projeto combina autenticação, formulários de cadastro, navegação entre módulos e suporte a uso offline.

## Destaques

- Autenticação com Clerk e provedores sociais.
- Cadastro de estabelecimentos com validações de CNPJ e CEP.
- Gestão de eventos, atrações e promoções.
- Interface responsiva para iOS e Android.
- Persistência local com Drift para apoiar o uso offline.
- Sincronização com Firebase.
- Arquitetura organizada no padrão MVVM.

## Stack

- Flutter
- Dart
- Firebase Firestore, Analytics e Crashlytics
- Clerk
- Provider
- GoRouter
- Drift

## Como executar

O aplicativo Flutter fica no diretório `bar_boss_mobile/`.

```bash
cd bar_boss_mobile
flutter pub get
flutter run
```

Para executar os testes:

```bash
flutter test
flutter test --coverage
```

Configure os serviços do Firebase e do Clerk nos ambientes iOS e Android antes de executar o app. Nunca versionar credenciais.

## Estrutura

```text
bar_boss_mobile/
└── lib/
    └── app/
        ├── core/          # Constantes, utilitários e widgets
        └── modules/       # Auth, cadastro, eventos e home
```

## Plataformas

- iOS 12+
- Android API 21+

## Contexto

Projeto público de portfólio focado em desenvolvimento mobile, arquitetura de produto e experiências que continuam úteis mesmo com conectividade limitada.
