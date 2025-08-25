# Dustfront[gd_scene load_steps=2 format=2]

[ext_resource path="res://main.tscn" type="PackedScene" id=1]

[resource]
config_version=4[gd_scene load_steps=1 format=2]

[node name="Main" type="Node2D"]extends KinematicBody2D

var speed = 200
var health = 100

func _physics_process(delta):
    var dir = Vector2.ZERO
    if Input.is_action_pressed("ui_right"):
        dir.x += 1
    if Input.is_action_pressed("ui_left"):
        dir.x -= 1
    if Input.is_action_pressed("ui_down"):
        dir.y += 1
    if Input.is_action_pressed("ui_up"):
        dir.y -= 1
    dir = dir.normalized()
    move_and_slide(dir * speed)[gd_scene load_steps=0 format=2]
[node name="Map" type="Node2D"][gd_scene load_steps=0 format=2]
[node name="Map" type="Node2D"][gd_scene load_steps=0 format=2]
[node name="Map" type="Node2D"]extends Node
func activate():
    print("Igniter class activated! Fire damage boost enabled.")extends Node
func activate():
    print("Trickster class activated! Temporary invisibility enabled.")extends Node
func activate():
    print("Phantom class activated! Silent movement enabled.")extends Node
func activate():
    print("Medic class activated! Heal teammates faster.")extends Node
func activate():
    print("Scout class activated! Extra vision range.")extends Node
func activate():
    print("Engineer class activated! Can repair vehicles faster.")extends Node
func activate():
    print("Juggernaut class activated! Extra health and armor.")name: Build Android APK

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Godot
        uses: firebelley/setup-godot@v1.1.0
        with:
          version: '4.2.1'
          use-dotnet: false

      - name: Export Android APK
        run: |
          mkdir -p build
          godot --headless --export-release "Android" build/Dustfront.apk

      - name: Upload APK
        uses: actions/upload-artifact@v3
        with:
          name: Dustfront-APK
          path: build/Dustfront.apk
