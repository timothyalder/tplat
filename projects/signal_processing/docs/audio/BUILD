load("//rules:doc.bzl", "doc_section")

doc_section(
    name = "audio",
    data = [":data"],
    index = "index.md",
    slug = "audio-signal-processing",
    visibility = ["//visibility:public"],
)

filegroup(
    name = "data",
    srcs = glob([
        "*.pdf",
        "*.wav",
    ]),
)
