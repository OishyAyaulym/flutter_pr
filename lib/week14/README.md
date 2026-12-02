# users_api

Users directory app (list, details, offline cache, profile).

## Run and build

    flutter run                                            # defaults
    flutter run --dart-define=USE_FAKES=true               # no network, fake users
    flutter run --dart-define-from-file=env/local.json     # local environment
    flutter build apk --release --dart-define-from-file=env/prod.json