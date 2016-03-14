Solidus stores images using paperclip. You can configure paperclip to store images on s3.

```
# config/initializers/paperclip.rb
if ENV['AWS_ACCESS_KEY_ID']
  Paperclip::Attachment.default_options.merge!(
    :storage => :fog,
    :fog_credentials => {
      :provider => "AWS",
      :aws_access_key_id => ENV['AWS_ACCESS_KEY_ID'],
      :aws_secret_access_key => ENV['AWS_SECRET_ACCESS_KEY']
    },
    :fog_directory => ENV["S3_BUCKET_NAME"]
  )

  Spree::Image.attachment_definitions[:attachment].delete(:url)
  Spree::Image.attachment_definitions[:attachment].delete(:path)
end
```

Using Cloudfront or other CDN.  If using AWS, the `gem "aws-sdk", "< 2.0"` will help.  Note that you need to use the version below 2.0 

```
#config/initializers/aws.rb
attachment_config = {

  s3_credentials: {
    access_key_id:     ENV['AWS_ACCESS_KEY_ID'],
    secret_access_key: ENV['AWS_SECRET_ACCESS_KEY'],
    bucket:            ENV['S3_BUCKET_NAME']
  },

  storage:        :s3,
  s3_headers:     { "Cache-Control" => "max-age=31557600" },
  s3_protocol:    "https",
  s3_region:      ENV['AWS_REGION'],
  url:            ':s3_alias_url',
  s3_host_alias:  ENV['CDN_HOST'],
  bucket:         ENV['S3_BUCKET_NAME'],

  styles: {
    mini:     "48x48>",
    small:    "100x100>",
    product:  "240x240>",
    large:    "600x600>"
  },

  path:          "/products/:id/:style/:basename.:extension",
  default_url:   "/products/:id/:style/:basename.:extension",
  default_style: "product",
}

attachment_config.each do |key, value|
   Spree::Image.attachment_definitions[:attachment][key.to_sym] = value
  end
end unless Rails.env.test?
```
