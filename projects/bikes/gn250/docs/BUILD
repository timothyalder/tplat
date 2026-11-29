load("//rules:doc.bzl", "doc_section")

doc_section(
    name = "docs",
    data = [":data"],
    index = "index.md",
    slug = "gn250",
    visibility = ["//visibility:public"],
)

filegroup(
    name = "data",
    srcs = glob([
        "*.jpg",
        "*.mp4",
        "*.svg",
    ], allow_empty = True),
)
