load("//rules:doc.bzl", "doc_section")

doc_section(
    name = "docs",
    data = [":data"],
    index = "index.md",
    slug = "led-controller",
    visibility = ["//visibility:public"],
)

filegroup(
    name = "data",
    srcs = glob([
        "*.svg",
        "*.jpg",
        "*.mp4",
        "*.tex",
    ]),
)
