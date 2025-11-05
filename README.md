## ViPER4Android FX

Integrate V4A by completing these steps:

1.  **Build System:** Add the config to **`device.mk`**:

    ```makefile
    $(call inherit-product, packages/apps/Viper4AndroidFx/config.mk)
    ```

2. .  **Audio Effects:** Using sed:

    ```bash
    sed -i "/v4a_standard_re {/,/}/d" audio_effects.conf
    sed -i "/v4a_re {/,/}/d" audio_effects.conf
    sed -i "s/^effects {/effects {\n  v4a_standard_re {\n    library v4a_re\n    uuid 90380da3-8536-4744-a6a3-5731970e640f\n  }/g" audio_effects.conf
    sed -i "s/^libraries {/libraries {\n  v4a_re {\n    path /vendor/lib\/soundfx\/libv4a_re.so\n  }/g" audio_effects.conf

    sed -i "/v4a_standard_re/d" audio_effects.xml
    sed -i "/v4a_re/d" audio_effects.xml
    sed -i "/<libraries>/ a\        <library name=\"v4a_re\" path=\"libv4a_re.so\"\/>" audio_effects.xml
    sed -i "/<effects>/ a\        <effect name=\"v4a_standard_re\" library=\"v4a_re\" uuid=\"90380da3-8536-4744-a6a3-5731970e640f\"\/>" audio_effects.xml
    ```
