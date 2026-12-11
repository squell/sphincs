* Generate a key:

      sq key generate --own-key --name "name" --email "email@domain.tld" --cannot-encrypt --cannot-authenticate --can-sign --profile rfc9580 --signing-algorithm=ALGO

  Substitute `slhdsa128s`, `slhdsa128f`, `slhdsa256s` for PQ signatures.

  Because of `--profile rfc9580`, these signatures will not be recognized by GnuPG.

* Configure git to use this kludgy script instead of gpg, by using `git config pgp.program /PATH/TO/SCRIPT`:

      if [ "$3" = "--verify" ]; then
          if sq verify --signature-file "$4"; then
              echo >&1 "[GNUPG:] SIG_ID "
              echo >&1 "[GNUPG:] GOODSIG "
          fi
      else
          if sq sign --signer "$3" --signature-file - 2> /dev/null; then
              echo >&2 '[GNUPG:] BEGIN_SIGNING H8'
              echo >&2 '[GNUPG:] SIG_CREATED D'
          fi
      fi

* Tell `git` to use the key: `git config user.signingkey YOUR_KEY_FINGERPRINT`

* Do not sign every commit as SLH-DSA signatures start at 7kb and can be 30kb
