load("//rules:doc.bzl", "doc_section")

doc_section(
    name = "autoencoder",
    data = [":data"],
    index = "index.md",
    slug = "autoencoder-modulation",
    visibility = ["//visibility:public"],
)

filegroup(
    name = "data",
    srcs = glob(["*.pdf"]),
)
