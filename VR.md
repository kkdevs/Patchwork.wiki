KKVR won't work out of the box with bepinex or patchwork, but can be fixed up.
You need to compile KKVR yourself:

* If you use hipoly overworld, you need to replace all instances of `_low` (2 places) so that the plugin looks for hipoly models.
* If you use plain bepinex, you need to change https://github.com/vrhth/KoikatuVR/blob/master/VRGIN.Template/Interpreters/ActionSceneInterpreter.cs#L61 to read as the following:

```_CameraSystem.GetComponent<ActionGame.CameraStateDefinitionChange>().ModeChangeForce(ActionGame.CameraMode.TPS)```

With plugin fixed up, the following files are copied into places:

* Copy contents of `Release\Plugins` (dlls and subfolders) into `BepInEx\ipa`
* Copy `Release\IPA\Data\Plugins\x86_64\*.dll `into `Koikatu_data\Mono`

Best is to just use the official zip, and replace koikatuvr.dll with the one you
compiled.

If you have issues / questions, there's a topic for VR https://github.com/kkdevs/Patchwork/issues/6
